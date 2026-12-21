# Design：astra-infra-skillhub（子仓）

> - **版本**：0.1.0 ｜ **状态**：草案 ｜ **日期**：2026-12-21
> - **性质**：子仓应用级 Design；SkillHub 4+1 视图、模块、数据与部署
> - **上位约束**：`doc:astra-infra-design@0.3.0`、`doc:astra-infra-srs@0.2.0`；组件子册 `doc:astra-infra-skillhub-srs@0.1.0`／`-design@0.1.0`
> - **配套 SRS**：[`astra-infra-skillhub-srs.md`](astra-infra-skillhub-srs.md) 0.1.0
> - **支撑材料**：仓内 `docs/01-system-architecture.md`、`docs/02-domain-model.md`、`docs/03-authentication-design.md`、`docs/06-api-design.md`、`docs/09-deployment.md`、`docs/14-skill-lifecycle.md`、`AGENTS.md`
> - **工作凭证**：astra-platform#1822

## 一、定位与边界

SkillHub 企业级自托管 Agent Skill 注册表（上游 `iflytek/skillhub`）；作为 infra 仓子模块聚合的既有组件（非域对象），不并入 Astra 统一身份／权限中心，不承载 MCP 协议。

## 二、场景视图（逻辑／进程）

```text
CLI（Bun/TS）｜Web（React 19+Vite）｜ClawHub 兼容客户端
  → server 8080（Spring Boot 3.2.3, Java 21, Maven）
      skillhub-app / domain / auth / search / storage / infra / notification
  → PostgreSQL 16（Flyway）+ Redis 7（Session/锁/幂等/限流/扫描流）+ S3/MinIO/LocalFile
  → scanner 8000（FastAPI；Redis Stream skillhub:scan:requests → ScanTaskConsumer → SkillScannerAdapter）
```

部署：dev `docker-compose.yml`（PG 5432、Redis 6379、MinIO 9000/9001、scanner 8000）；release `compose.release.yml`（server 8080、web 80、PG／Redis 127.0.0.1、镜像 `ghcr.io/iflytek/skillhub-*`）；K8s `deploy/k8s/`、Helm `charts/skillhub`。

## 三、逻辑与开发视图

| 层 | 模块 | 职责 |
| --- | --- | --- |
| 应用层 | `server/skillhub-app` | 启动装配、controller（admin/portal）、compat（ClawHub）、security、ratelimit、stream（SSE）、task、metrics、projection |
| 领域层 | `server/skillhub-domain` | skill/namespace/review/security/social/audit/idempotency/governance/notification 等实体与服务；SKILL.md frontmatter 解析与包校验 |
| 认证 | `server/skillhub-auth` | OAuth2/OIDC、Device Flow、API Token、RBAC、AccessPolicy、Session |
| 搜索／存储 | `server/skillhub-search`、`server/skillhub-storage` | PG FTS SPI；LocalFile/S3 SPI |
| 基础设施 | `server/skillhub-infra`、`server/skillhub-notification` | JPA 仓储实现、通知 |
| 前端／CLI／扫描 | `web/`、`cli/`、`scanner/` | React 19 UI；`@astron-team/skillhub` Bun CLI；Python FastAPI 安全扫描 |

依赖方向：`app → domain, auth, search, storage, infra`；`infra → domain`；`auth/search → domain`；`storage` 纯 SPI；禁止领域层依赖基础设施。

## 四、接口与数据契约

- 响应信封 `{code,msg,data,timestamp,requestId}`；分页 `{items,total,page,size}`；限流 429＋`Retry-After`；OpenAPI 两份规格。
- 接口组与 ClawHub 兼容路径见组件子册与 `docs/06-api-design.md`。
- 领域实体与 RBAC 见组件子册 §三 与 `docs/02-domain-model.md`、`docs/03-authentication-design.md`、`docs/14-skill-lifecycle.md`。
- 存储键：`skills/{skillId}/{versionId}/{filePath}`、`packages/.../bundle.zip`；`SKILLHUB_STORAGE_PROVIDER=s3`。

## 五、数据模型与存储

PostgreSQL 为主事实源（Flyway 迁移）；Redis 承担 Session、分布式锁、幂等记录、限流与扫描流；对象存储可替换 LocalFile／S3／MinIO；审计 `audit_log` 只增。

## 六、部署与运行约束

见组件子册 `astra-infra` 仓 `docs/components/astra-infra-skillhub-design.md` §五（compose／Helm／环境变量 `SKILLHUB_*`、`SPRING_*`、OIDC／SMTP、`BOOTSTRAP_ADMIN_*`）；镜像／发布配置校验目标 `make validate-release-config`；凭据不入仓库与日志。

## 七、风险与未决

文件限额口径漂移（`docs/07-skill-protocol.md` vs `AGENTS.md`）；ClawHub 兼容端点清单表述差异；异步 SDK 覆盖有限；外部镜像发布通道与内部治理对齐；Scanner 不支持 riscv64。

## 八、修订

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| 0.1.0 | 2026-12-21 | 首版子仓 Design（#1822）；未改代码 |
