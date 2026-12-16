# Spec Delta

## Purpose

定义两个业务子项目容器镜像的构建与发布契约，使每个服务都能以不可变镜像经 Harbor 分发，并以可预测的启动行为在任意具备容器运行时的目标机上运行。

## ADDED Requirements

### Requirement: data-task-adapter 镜像可独立构建并启动 HTTP 与 Dubbo 服务

`data-task-adapter` 子仓库 SHALL 提供 Dockerfile，以子仓库根目录为构建上下文，产出的镜像以 JDK 17 运行环境启动 Spring Boot fat jar，默认监听 HTTP 8080 与 Dubbo 20880，且启动命令必须包含 `--add-opens java.base/java.lang=ALL-UNNAMED` 与 `--add-opens java.base/java.math=ALL-UNNAMED`。

#### Scenario: 镜像构建成功
- **WHEN** 在 `data-task-adapter` 目录执行 `docker build` 并传入版本标签
- **THEN** 生成的镜像可直接以 `docker run` 启动，无需宿主机安装 JDK 或 Maven

#### Scenario: 服务在容器内监听默认端口
- **WHEN** 使用合法环境变量启动 adapter 容器
- **THEN** 容器内 HTTP 8080 与 Dubbo 20880 开始监听，访问 `http://<容器地址>:8080/media/manuscripts/{id}/title` 返回 `{code, msg, data}` 信封

#### Scenario: JVM 参数随启动命令生效
- **WHEN** adapter 容器启动并导出 Dubbo 服务
- **THEN** 启动过程中不因 `java.lang` 反射抛出 `InaccessibleObjectException`

### Requirement: publish-compliance-monitor 镜像可独立构建并启动服务

`publish-compliance-monitor` 子仓库 SHALL 提供 Dockerfile，以子仓库根目录为构建上下文，基于 Python 3.14 并按 `uv.lock` 安装运行期依赖（不含 dev 依赖），容器启动时以后台无热重载方式运行 FastAPI 应用并监听 `SERVICE_PORT`（默认 8001）。

#### Scenario: 镜像构建成功
- **WHEN** 在 `publish-compliance-monitor` 目录执行 `docker build` 并传入版本标签
- **THEN** 生成的镜像可直接以 `docker run` 启动，无需宿主机安装 Python 或 uv

#### Scenario: 服务无热重载启动
- **WHEN** 启动 monitor 容器
- **THEN** 进程以单次加载方式监听 `0.0.0.0:${SERVICE_PORT}`，不启用 uvicorn reload，且 `/health` 返回 `{"status":"ok"}`

#### Scenario: 运行期目录可写
- **WHEN** monitor 容器在默认工作目录启动并处理请求
- **THEN** 注册中心客户端目录 `.tmp/nacos` 与输出目录 `output` 可正常创建/写入，不因权限或只读文件系统失败

### Requirement: 镜像不内置敏感配置与部署期数据

两个镜像 MUST NOT 包含 `publish-compliance-monitor/config.json`、`.env`、数据库口令、内部令牌或构建机本地运行期文件；所有部署相关配置通过环境变量或挂载文件在启动时注入。

#### Scenario: 检查镜像内容
- **WHEN** 检查构建完成的 monitor 镜像文件系统
- **THEN** 镜像中不存在 `config.json`、`.env` 与 `output/`、`.tmp/` 目录内容

#### Scenario: 缺失必需配置时显式失败或告警
- **WHEN** 启动 monitor 容器时未挂载 `config.json`
- **THEN** 服务启动本身不因缺失 `config.json` 崩溃，运行图时按既有口径以配置错误失败并记录原因

### Requirement: 镜像经 Harbor 构建发布且标签可指定

镜像发布地址 SHALL 为 `harbor.cpcwdev.com/data-task-system/data-task-adapter:<tag>` 与 `harbor.cpcwdev.com/data-task-system/publish-compliance-monitor:<tag>`；tag 默认 `latest`，支持通过构建参数/环境变量覆盖为版本号；各子仓库 SHALL 提供构建并推送镜像的脚本或命令说明，包含推送前登录 `harbor.cpcwdev.com` 的提示。

#### Scenario: 默认标签构建推送
- **WHEN** 在子仓库执行构建发布命令且未指定 tag
- **THEN** 镜像以 `harbor.cpcwdev.com/data-task-system/<服务名>:latest` 命名并推送

#### Scenario: 指定版本标签构建推送
- **WHEN** 执行构建发布命令并指定 `v1.0.0`
- **THEN** 镜像以 `harbor.cpcwdev.com/data-task-system/<服务名>:v1.0.0` 命名并推送
