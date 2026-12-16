# Spec Delta

## Purpose

定义通过 Docker Compose 启动 data-task-adapter 与 publish-compliance-monitor 两个服务的编排契约，使二者在复用现有内网 Nacos/MySQL/Redis 的前提下可通过环境变量配置、稳定发现彼此并对外提供 HTTP 服务。

## ADDED Requirements

### Requirement: Compose 编排两个业务服务并复用外部内网中间件

根仓库 SHALL 提供 `compose.yaml`，仅定义 `data-task-adapter` 与 `publish-compliance-monitor` 两个服务；Nacos、MySQL、Redis 等中间件不包含在编排内，其地址与凭据 MUST 通过环境变量注入。

#### Scenario: 启动两个服务
- **WHEN** 在配置好外部环境变量后执行 `docker compose up -d`
- **THEN** 两个容器以 Harbor 镜像启动并进入运行状态，不依赖编排内的数据库或注册中心容器

#### Scenario: 缺少必需环境变量
- **WHEN** 未提供 `NACOS_SERVER` 等必需变量就执行启动
- **THEN** 按各服务既有行为报错（adapter 因 Nacos 地址缺失启动失败，monitor 注册能力关闭），并在 compose 配置中通过环境变量声明或默认值明确暴露该依赖

### Requirement: 服务通过 Nacos 注册的地址对调用方可达

compose 配置 MUST 暴露可覆盖的注册地址变量 `NACOS_REGISTER_IP`（adapter）与 `REGISTER_IP`（monitor）并映射所需端口（adapter `8080`、`20880`；monitor `8001` 或 `SERVICE_PORT`），使注册到 Nacos 的实例地址为调用方可访问的宿主机地址而非容器内网地址。

#### Scenario: 显式注册地址生效
- **WHEN** 设置了宿主机可达 IP 并启动两个容器
- **THEN** Nacos 上 `data-task-adapter`（HTTP，dev 空间 DEFAULT_GROUP）与 `data-task`（dev 空间 DEFAULT_GROUP，与 `src/server/registry.py` 的 `NAMESPACE_ID` 一致）实例的 ip:port 为宿主机 IP 与映射端口，可被对应调用方访问

#### Scenario: monitor 发现 adapter
- **WHEN** monitor 容器需要查询稿件标题/列表/详情且 `NACOS_SERVER` 已配置
- **THEN** 它通过 Nacos 发现健康 adapter 实例并通过映射端口成功调用，返回 `code: 200`

### Requirement: 配置文件与运行期数据通过挂载提供

monitor 的 `config.json` MUST 以只读挂载或外部配置文件方式提供到容器工作目录；`output/` 与 `.tmp/` SHALL 支持挂载为持久卷或可写目录；adapter 不需要持久化数据卷。

#### Scenario: 挂载 config.json 启动
- **WHEN** 将宿主机 `config.json` 挂载到 monitor 容器工作目录后启动
- **THEN** 服务端跑图读取到 `account_name` 等配置，不把该文件写入镜像

#### Scenario: 输出目录持久化
- **WHEN** monitor 写入 `output/` 下产物或 `.tmp/nacos/` 运行时文件
- **THEN** 文件落在挂载卷或容器可写层，容器重建后仍按预期可恢复/可清理

### Requirement: 启动顺序与依赖通过健康检查体现

compose 配置 SHALL 为两个服务定义健康检查，monitor 对 adapter 的使用通过 Nacos 发现而非固定 host 依赖；优先启动 adapter 并在其健康后启动 monitor（可使用 `depends_on` + `condition: service_healthy`）。

#### Scenario: adapter 健康后启动 monitor
- **WHEN** 执行 `docker compose up -d`
- **THEN** monitor 在 adapter 健康检查通过后启动，日志中注册成功记录指向可达地址
