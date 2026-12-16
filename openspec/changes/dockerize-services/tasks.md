# Tasks

## 1. data-task-adapter 镜像与发布

- [x] 1.1 在 `data-task-adapter/` 新增 `.dockerignore`（排除 `target/`、`*.log`、`.agents`/`.qoder` 等本地目录）与多阶段 `Dockerfile`（`maven:3.9-eclipse-temurin-17` 构建 `mvn -B -Dmaven.test.skip=true package`（跳过测试与测试编译，降低构建内存峰值），`eclipse-temurin:17-jre` 运行并固定 `--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.math=ALL-UNNAMED`，非 root 用户，`EXPOSE 8080 20880`）；验证：`docker build` 成功且 `docker run --rm --entrypoint java <image> -version` 输出 JDK 17
- [x] 1.2 为 adapter 镜像配置健康检查（探测 HTTP 端口）并验证：单独以最小环境变量（`NACOS_SERVER` 等）`docker run` 后容器状态变为 healthy、日志无 `InaccessibleObjectException`
- [x] 1.3 在 `data-task-adapter/scripts/` 新增 `build-image.ps1`（并附 `build-image.sh` 或 README 等价命令），默认 tag `latest`、支持 `TAG` 覆盖，构建并推送 `harbor.cpcwdev.com/data-task-system/data-task-adapter:<tag>`，登录提示；验证：`powershell -File scripts/build-image.ps1 -DryRun` 或构建命令输出目标镜像名正确（实际推送需 Harbor 凭据）
- [x] 1.4 在 `data-task-adapter/README.md` 增加容器构建发布与运行说明（环境变量清单、端口、JVM 参数说明）；验证：文档中命令可按步骤复现镜像构建与 `docker run`

## 2. publish-compliance-monitor 镜像与发布

- [x] 2.1 在 `publish-compliance-monitor/` 新增 `.dockerignore`（排除 `.venv`、`.git`、`output`、`.tmp`、`*.sqlite`、`__pycache__`、`tests`、`data`、`config.json`、`.env`，保留 `src/` 含 `src/skills` 与 `src/tools/vendor`）与 `Dockerfile`（`python:3.14-slim` + uv，先 `uv sync --frozen --no-dev --no-install-project` 再拷源码，`CMD` 用不带 reload 的 `uvicorn src.server.main:app --host 0.0.0.0 --port ${SERVICE_PORT:-8001}`，非 root 用户，`/app/output`、`/app/.tmp` 可写）；验证：`docker build` 成功且镜像内无 `config.json`、`.env`、`.venv` 之外的本地产物
- [x] 2.2 为 monitor 镜像配置健康检查（`/health`）；验证：在无 `config.json` 挂载的情况下容器仍可启动并通过 `/health`，`docker exec` 确认 `/app/.tmp`、`/app/output` 可由运行用户写入
- [x] 2.3 在 `publish-compliance-monitor/scripts/` 新增 `build-image.ps1`（并附 `build-image.sh` 或 README 等价命令），默认 tag `latest`、支持 `TAG` 覆盖，构建并推送 `harbor.cpcwdev.com/data-task-system/publish-compliance-monitor:<tag>`，登录提示；验证：脚本输出目标镜像名正确（实际推送需 Harbor 凭据）
- [x] 2.4 在 `publish-compliance-monitor/README.md` 增加容器构建发布与运行说明（依赖的 `config.json` 挂载、环境变量、端口/注册变量）；验证：文档中命令可按步骤复现镜像构建与 `docker run`

## 3. 根仓库 Compose 编排

- [x] 3.1 在根仓库新增 `compose.yaml`，仅定义 `data-task-adapter` 与 `publish-compliance-monitor` 两个 service，镜像指向 `harbor.cpcwdev.com/data-task-system/<name>:${IMAGE_TAG:-latest}`，端口映射 `8080:8080`、`20880:20880`、`8001:8001`，注入 `NACOS_REGISTER_IP`/`REGISTER_IP`（由 `HOST_IP` 提供）与各服务环境变量，并加 `restart: unless-stopped`、健康检查与 monitor 对 adapter 的 `depends_on: service_healthy`；验证：`docker compose config` 校验通过并渲染出全部环境变量与端口
- [x] 3.2 在 compose 中挂载 monitor 的 `./publish-compliance-monitor/config.json:/app/config.json:ro`，为 `output`、`.tmp` 配置卷或绑定挂载；验证：`docker compose config` 可见挂载项，且启动后的容器内可读到 `config.json`
- [x] 3.3 新增根目录 `.env.example`（列出 `HOST_IP`、`IMAGE_TAG`、`NACOS_SERVER`、`NACOS_USERNAME`、`NACOS_PASSWORD`、`MEDIA_NACOS_NAMESPACE`、`DATA_TASK_BASE_URL`、`DATA_TASK_TOKEN`、`MEDIA_SAME_TOKEN_REDIS_*`、`DATABASE_URL`、`INTERNAL_API_TOKEN`、`BL_TOKEN` 等并注释必填/默认值，不含真实密钥）；验证：`.env.example` 中每个变量都在 `compose.yaml` 或服务配置中有对应引用/说明

## 4. 集成验证

- [ ] 4.1 推送两个镜像到 Harbor 后，在目标机按 `.env.example` 配置并执行 `docker compose up -d`；验证：两个容器运行且 healthy，`curl http://<HOST_IP>:8001/health` 返回 `{"status":"ok"}`
- [ ] 4.2 在 Nacos 控制台/接口核对注册实例：`data-task-adapter`（dev 空间 `DEFAULT_GROUP`）与 `data-task`（dev 空间，见 `src/server/registry.py` 的 `NAMESPACE_ID`）的 ip:port 均为宿主机 IP + 映射端口且健康；验证：适配层 HTTP 端点 `GET /media/manuscripts/{id}/title` 返回 `{code,msg,data}`，monitor 日志出现注册成功行
- [ ] 4.3 验证 monitor 通过 Nacos 发现 adapter 调用成功（触发一次稿件查询或查看调用日志）；验证：返回 `code: 200` 且无 `No provider available` / 连接拒绝错误
