# Proposal

## Why

`data-task-adapter` 与 `publish-compliance-monitor` 目前只能靠本机工具链（JDK 17 + Maven、Python 3.14 + uv）直接运行，部署依赖人工环境准备，缺乏一致的交付物。需要将两个服务容器化，以镜像为不可变交付物，经 Harbor 分发，并可配置地接入现有内网 Nacos/MySQL/Redis 启动。

## What Changes

- 为 `data-task-adapter` 新增多阶段 `Dockerfile`（Maven/JDK 17 构建 fat jar → JRE 17 运行镜像），镜像内固定启动参数与 `--add-opens` JVM 参数。
- 为 `publish-compliance-monitor` 新增 `Dockerfile`（Python 3.14 + uv，按 `uv.lock` 安装依赖，不携带 dev 依赖），以不带 `reload` 的 uvicorn 命令启动。
- 两个子仓库各新增构建发布脚本/说明：`docker build` 后推送至 `harbor.cpcwdev.com/data-task-system/<服务名>:<tag>`，tag 默认 `latest`、可传版本号；推送前需 `docker login harbor.cpcwdev.com`。
- 根仓库新增 `compose.yaml`：仅编排两个业务容器，外部 Nacos/MySQL/Redis 地址与凭据全部通过环境变量注入；使用 `REGISTER_IP` / `NACOS_REGISTER_IP` + 端口映射保证 Nacos 注册地址可达。
- `publish-compliance-monitor` 的 `config.json`、`.env` 不作为镜像内容，通过挂载或环境变量提供；`output/`、`.tmp/` 等运行期目录保证可写/可挂载。
- 敏感信息（数据库口令、令牌、`config.json`）不进入镜像与仓库。

## Capabilities

### New Capabilities

- `container-images`: 两个子项目 Docker 镜像的构建契约（构建上下文、基础镜像、启动命令、健康检查、构建发布流程与 Harbor 镜像命名）。
- `compose-deployment`: 根仓库 Compose 启动契约（服务编排、环境变量注入、Nacos 注册地址配置、配置/数据卷挂载、启动依赖顺序）。

### Modified Capabilities

（无）

## Impact

- 新增文件：`data-task-adapter/Dockerfile`、`publish-compliance-monitor/Dockerfile`、各仓库构建发布脚本/说明、根仓库 `compose.yaml`（及可选 `.env.example`）。
- 不改动服务业务代码与接口；仅可能补充容器运行所需的配置示例与文档。
- 运行环境依赖：目标机 Docker / Docker Compose 可访问 `harbor.cpcwdev.com` 与内网 Nacos、MySQL、Redis、`data-task`、`dep-media`。
