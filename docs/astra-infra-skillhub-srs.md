# SRS：astra-infra-skillhub（子仓）

> - **版本**：0.1.0 ｜ **状态**：草案 ｜ **日期**：2026-12-21
> - **性质**：子仓应用级 SRS；SkillHub 企业 Agent Skill 注册表的对外行为与验收
> - **上位约束**：`doc:astra-infra-srs@0.2.0`、`doc:astra-infra-design@0.3.0`；组件子册 `doc:astra-infra-skillhub-srs@0.1.0`／`doc:astra-infra-skillhub-design@0.1.0`
> - **支撑材料**：仓内 `docs/00-product-direction.md`～`docs/24-*`（既有设计）/ `AGENTS.md` / `README.md`
> - **工作凭证**：astra-platform#1822

## 一、适用范围与非目标

**范围**：SkillHub（Apache-2.0，上游 `iflytek/skillhub`）企业级自托管 Agent Skill 注册表：Skill 发布、发现、检索、版本生命周期与审核、命名空间与成员治理、安全扫描、社区（收藏／评分／订阅）、REST API、React Web UI、ClawHub 兼容层、Bun/TS CLI、FastAPI Scanner。后端 Spring Boot 3.2.3／JDK 21／Maven 多模块，PostgreSQL 16＋Redis 7＋LocalFile/S3。

**非目标**：不并入 Astra 统一身份与权限中心（SkillHub 自有 OAuth2/OIDC／RBAC）；不提供 MCP 协议；不属两个 MCP 产品面工具组。

## 二、行为与验收

| 编号 | 行为要求 | 验收 |
| --- | --- | --- |
| SKH-SRS-01 | 生命周期：`DRAFT→SCANNING→SCAN_FAILED|UPLOADED→PENDING_REVIEW→PUBLISHED|REJECTED`＋`YANKED`；普通用户上传进审核，`SUPER_ADMIN` 可直接发布 | 流程集成测试 |
| SKH-SRS-02 | 坐标／命名空间：`@namespace/slug`；`GLOBAL`／`TEAM`；`OWNER`／`ADMIN`／`MEMBER` 成员角色 | 接口测试＋权限负例 |
| SKH-SRS-03 | Skill 包协议：`SKILL.md` frontmatter、`x-astron-compliance`、目录白名单、限额、安装目录优先级、ClawHub slug 映射（限额口径冲突以子仓文档登记说明为准） | 包校验单测 |
| SKH-SRS-04 | 认证授权：OAuth2/OIDC 授权码、AccessPolicy（OPEN／PROVIDER_ALLOWLIST／EMAIL_DOMAIN／SUBJECT_WHITELIST）、Device Flow、API Token（SHA-256 哈希，scopes `skill:read|publish|delete`、`token:manage`）、本地密码与重置、私有 SSO；平台角色 `SUPER_ADMIN`／`SKILL_ADMIN`／`USER_ADMIN`／`AUDITOR`；权限矩阵见 `docs/03-authentication-design.md` §10 | 认证／授权测试 |
| SKH-SRS-05 | API：信封 `{code,msg,data,timestamp,requestId}`；分页 `{items,total,page,size}`；接口组 Public／Auth／Token／CLI／Admin／Namespace／OAuth；限流 429＋`Retry-After`；OpenAPI `openapi-native.json`／`openapi-compat-clawhub.json` | 接口契约测试 |
| SKH-SRS-06 | ClawHub 兼容：`GET /.well-known/clawhub.json`＋`/api/v1/{whoami,search,resolve,download/{slug}/{version},publish}` | 兼容测试 |
| SKH-SRS-07 | 安全扫描：Redis Stream `skillhub:scan:requests` → `ScanTaskConsumer` → `SkillScannerAdapter` → Scanner `:8000/health`；扫描状态与结果参与审核 | 扫描流集成测试 |
| SKH-SRS-08 | 存储与一致性：PG 16＋Flyway；Redis 7（Session 8h、分布式锁、幂等记录、限流、扫描流）；对象存储 LocalFile／S3（键 `skills/{skillId}/{versionId}/{filePath}`）；`idempotency_record` | 存储／幂等测试；Redis 集群测试 |
| SKH-SRS-09 | 搜索：PostgreSQL FTS（`skill_search_document.search_vector`），SPI 可替换 | 搜索测试 |
| SKH-SRS-10 | 治理与社区：报告／治理通知、推广请求、审计日志、收藏／评分／订阅；SCANNER 与前端展示联动 | 治理／社区接口测试 |
| SKH-SRS-11 | 部署：`compose.release.yml`（server 8080／web 80／PG／Redis 仅 127.0.0.1／scanner）、dev compose（PG 5432、Redis 6379、MinIO 9000/9001、scanner 8000）、K8s／Helm（`charts/skillhub` 0.1.0）；`BOOTSTRAP_ADMIN_*` | 配置检查＋启动 smoke |

## 三、接口契约

见组件子册 `astra-infra` 仓 `docs/components/astra-infra-skillhub-design.md` §四 与仓内 `docs/06-api-design.md`、`docs/07-skill-protocol.md`、`docs/03-authentication-design.md`。

## 四、数据与状态

实体：`namespace`、`namespace_member`、`skill`、`skill_version`、`skill_file`、`skill_tag`、`review_task`、`promotion_request`、`skill_star`、`skill_rating`、`user_account`、`identity_binding`、`api_token`、`audit_log`、RBAC 表、`skill_search_document`、`idempotency_record`；用户标识 string。无平台 `astra` 库访问；凭据不入仓库与日志。

## 五、非功能需求

安全（Token 哈希、密码哈希、Session 8h、扫描阻断、网络隔离）；可靠性（Flyway、分布式锁、幂等、扫描异步重试）；性能（PG FTS、分页、限流）；兼容 JDK 21／Spring Boot 3.2.3／React 19／Python Scanner／Bun CLI／Scanner 不支持 riscv64；模块化单体依赖方向 app → domain/auth/search/storage/infra。

## 六、验证与追踪

子仓 `Makefile`：`dev`／`dev-all`／`staging`／`build`／`test`／`generate-api`／`validate-release-config`／`publish-cli`／`docs-*`／`test-redis-cluster`；具体结果由子仓 CI 与发布记录提供。

## 七、修订

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| 0.1.0 | 2026-12-21 | 首版子仓 SRS（#1822）；未改代码 |
