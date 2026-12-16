# Design

## Context

两个子项目是各自独立的 git 仓库，被根仓库 `.gitignore` 忽略；根仓库作为组织仓库存放 `openspec/` 与组合启动用的 `compose.yaml`。现状（见 proposal.md）：
- `data-task-adapter`：Maven 多模块，JDK 17，`data-task-provider` 产出 Spring Boot 2.7.18 fat jar；启动需 `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.math=ALL-UNNAMED`；监听 HTTP 8080 与 Dubbo 20880；配置全部可由环境变量覆盖（`application.yml`）。
- `publish-compliance-monitor`：`pyproject.toml` + `uv.lock`，Python 3.14；FastAPI/uvicorn，`SERVICE_PORT` 默认 8001；`config.json` 从当前工作目录读取且被 gitignore；`.env`/环境变量提供 `DATABASE_URL` 等；`src/main.py` 带 `reload=True`；运行时写 `<repo>/.tmp/nacos/`（按源码路径解析）与 `output/`；skill 按包内路径加载（`src/skills`），不依赖 cwd。
- 两者都向 Nacos 注册自身 IP（adapter 经 `NACOS_REGISTER_IP` 三级取值；monitor 经 `REGISTER_IP` + 出口探测），monitor 通过 Nacos 发现 adapter 后直连其 `ip:port`。
- 交付模式已确认：构建期产出并推送镜像到 `harbor.cpcwdev.com/data-task-system/<服务名>:<tag>`，启动期只拉取/运行；中间件复用现有内网服务。

## Goals / Non-Goals

**Goals:**
- 每个子仓库自带 Dockerfile 与构建发布脚本/说明，镜像可独立构建运行。
- 根仓库 `compose.yaml` 一键组合启动两个服务，中间件地址/凭据完全由环境变量注入。
- 容器化不改动业务代码与接口，不把敏感配置写入镜像。

**Non-Goals:**
- 不在 compose 内拉起 Nacos/MySQL/Redis。
- 不引入 CI/CD 流水线配置（只提供本地可执行的构建发布脚本/命令，便于接入现有 CI）。
- 不做 Kubernetes/Helm 清单。
- 不重构 `publish-compliance-monitor` 的配置读取方式（`config.json` 仍按 cwd 读取，用挂载解决）。

## Decisions

### D1. 镜像构建上下文与 Dockerfile 位置
各子仓库根目录放 `Dockerfile`，构建上下文为子仓库根。根仓库 `compose.yaml` 只引用 Harbor 镜像（`image:`），不负责 `build:`（B 模式：启动侧只 pull/run；本地构建用各自子仓库脚本）。

### D2. data-task-adapter 采用多阶段构建
- 构建阶段 `maven:3.9-eclipse-temurin-17`：`mvn -B -DskipTests package`（同时需将 `data-task-api` 装进同一次 reactor，根 pom 多模块直接 `package` 即可，无需先 `install`）。可先拷贝 pom 预热依赖缓存层。
- 运行阶段 `eclipse-temurin:17-jre`：只拷贝 `data-task-provider/target/*.jar` 为 `/app/app.jar`；非 root 用户运行；`EXPOSE 8080 20880`。
- 启动命令固定 `java --add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.math=ALL-UNNAMED -jar /app/app.jar`，避免直接 `java -jar` 漏参数。
- 健康检查：`GET http://127.0.0.1:8080/` 或现有 HTTP 端点（镜像内可用 `curl`/`wget` 若存在，否则用 JRE 镜像自带的 `curl` 不可用时可安装 `curl` 或由 compose healthcheck 用 `bash` TCP 探测）；优先采用镜像内 `curl` 或 compose `healthcheck` 用 `wget`/`java` 小探测，实施时按基础镜像实际可用工具确定。

### D3. publish-compliance-monitor 基于 Python 3.14 + uv
- 基础镜像 `python:3.14-slim`（或 `ghcr.io/astral-sh/uv:python3.14-bookworm-slim`），从官方镜像拷贝 `uv` 二进制。
- 构建：先拷贝 `pyproject.toml`、`uv.lock`，`uv sync --frozen --no-dev --no-install-project`（项目本身非可安装包，运行直接用源码）；再拷贝 `src/`。安装到容器内 `.venv` 或系统环境，启动用 `uv run` 或直接 venv 内 `uvicorn`。
- 启动命令：`uvicorn src.server.main:app --host 0.0.0.0 --port ${SERVICE_PORT:-8001}`，不使用 `src/main.py`（其 `reload=True` 与容器不匹配），故不改业务代码。
- 工作目录 `/app`，`EXPOSE 8001`；创建非 root 用户并保证 `/app/output`、`/app/.tmp` 可写（`chown` 给运行用户，`.tmp/nacos` 由应用按 `Path(__file__).resolve().parents[2]/.tmp` 创建）。
- 健康检查：`GET /health`。
- 构建上下文 `.dockerignore` 排除 `.venv`、`.git`、`output`、`.tmp`、`*.sqlite`、`__pycache__`、`tests`、`data`、`views`、`config.json`、`.env` 等（注意 `src/skills`、`src/tools/vendor` 必须保留）。

### D4. 外部依赖与注册地址
- compose 从环境变量/`.env` 读取 `NACOS_SERVER`、`NACOS_USERNAME`、`NACOS_PASSWORD`、`MEDIA_NACOS_NAMESPACE`、`NACOS_HTTP_GROUP`、`NACOS_HTTP_NAMESPACE`、`DATA_TASK_BASE_URL`、`DATA_TASK_TOKEN`、`MEDIA_SAME_TOKEN_REDIS_*`、`DATABASE_URL`、`INTERNAL_API_TOKEN`、`BL_TOKEN` 等，按服务分配。
- `NACOS_REGISTER_IP`（adapter）与 `REGISTER_IP`（monitor）设为宿主机内网 IP（通过根 `.env` 的 `HOST_IP` 传入），端口映射 `8080:8080`、`20880:20880`、`8001:8001`；容器监听端口与注册端口一致（adapter 固定 8080/monitor 由 `SERVICE_PORT` 控制，映射保持 1:1 以便注册端口等于宿主机映射端口）。
- 监测到 adapter 的 `MEDIA_BLOCKED_HOSTS` 默认含 `172.30.0.1,192.168.6.198`，容器化后仍保留默认值，允许环境变量覆盖。
- monitor 的 `config.json` 由 compose 以只读卷挂载 `./publish-compliance-monitor/config.json:/app/config.json:ro`（不存在时需由部署方提供，或挂载目录）；`output` 与 `.tmp` 可按需命名卷/绑定挂载。

### D5. Compose 编排
- 根仓库 `compose.yaml` 定义 `data-task-adapter`、`publish-compliance-monitor` 两个 service，`image: harbor.cpcwdev.com/data-task-system/<name>:${IMAGE_TAG:-latest}`，`restart: unless-stopped`，各自 `healthcheck`，monitor `depends_on` adapter `condition: service_healthy`（可选，因发现经 Nacos 不硬依赖，但用于启动顺序）。
- 提供 `.env.example` 列出所有必填/可选变量与说明；不提交真实 `.env`。

### D6. 构建发布脚本
各子仓库新增 `scripts/build-image.ps1` 与 `scripts/build-image.sh`（或统一 `build-image.sh`；Windows 环境为主，提供 `.ps1` 并附等价命令说明）：`TAG=${TAG:-latest}`，`docker build -t harbor.cpcwdev.com/data-task-system/<name>:$TAG .` + `docker push`，提示先 `docker login harbor.cpcwdev.com`。

## Risks / Trade-offs

- [bridge 网络下注册地址/端口映射失配] → 强制使用显式 `REGISTER_IP`/`NACOS_REGISTER_IP` 且端口 1:1 映射；文档说明不设置时的失败表现；若目标机是 Linux 且允许，也可选 `network_mode: host` 作为备选但默认用 bridge+显式 IP。
- [monitor 镜像体积大（langchain、mitmproxy）] → `--no-dev`、`.dockerignore` 排除测试与本地数据、分层缓存；后续可评估是否精简未用重依赖（不在本次范围）。
- [config.json 缺失导致运行失败] → compose 挂载必填文件，`.env.example`/README 提示；镜像不内置。
- [基础镜像 python:3.14 slim 体积/可用性] → 若官方 slim 镜像不可用则改用 `uv` 官方镜像并固定版本。
- [密码/令牌泄漏] → 不在 Dockerfile/镜像/compose 默认值写入敏感值；.env 由部署方维护，compose 仅引用变量。
- [adapter 启动依赖 Nacos 可用] → 属既有行为；健康检查与 compose 提示可配置 `restart: unless-stopped` 等待外部依赖就绪。

## Migration Plan

1. 实施后在各自子仓库构建并推送镜像到 Harbor。
2. 目标机创建 `.env`（按 `.env.example`），执行 `docker compose up -d`。
3. 验证 Nacos 上实例地址为宿主机 IP、端口可达，monitor `/health` 正常、adapter HTTP 端点返回正常信封。
4. 回滚：`docker compose down` 后切回旧镜像 tag 重新 `up -d`，或按原方式在宿主机直接运行。
