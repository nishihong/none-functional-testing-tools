# PrecisionQA 精准测试平台 Task List

## Project Information

- **Project Name**: PrecisionQA 精准测试平台 - Phase 1 MVP
- **Branch**: feature_nishihong
- **Issue**: #001 - PrecisionQA 精准测试平台建设
- **Objective**: 构建代码覆盖率采集、依赖图分析、变更影响分析和规则引擎推荐的精准测试 MVP，实现回归测试执行量降低 60%+
- **Priority**: High priority tasks executed first
- **Reference Documents**:
  - DIP: `docs/specs/precision_testing/03_FIP_Template.md`
  - Requirements: `docs/specs/precision_testing/02_Requirements_Template.md`
  - Gap Analysis: `docs/specs/precision_testing/01_GAP_Analysis_Template.md`

---

## Execution Rules

1. Execute tasks by priority (HIGH > MEDIUM > LOW) and dependency order
2. All phases must complete in order: Phase 0 -> Phase 1 -> Phase 2 -> Phase 3 -> Phase 4
3. Each task requires validation against acceptance criteria before marking as COMPLETED
4. Commit code after each task completion using conventional commit format
5. Mark task as BLOCKED immediately if encountering unresolvable issues and escalate within 4 hours
6. All tasks must include passing tests (unit, integration, or E2E as appropriate) before COMPLETED
7. Deploy to environments in order: dev -> test -> staging -> prod

---

## Task Status Legend

- COMPLETED: Completed and validated
- IN_PROGRESS: Currently executing
- PENDING: Waiting to execute
- BLOCKED: Blocked, requires manual intervention
- CANCELLED: Cancelled or deprioritized

## Priority Legend

- HIGH: High priority, affects core functionality
- MEDIUM: Medium priority, important but not urgent
- LOW: Low priority, optimization and enhancement features

---

## Phase 0: Pre-Development Setup

### Task 0.1: Kubernetes Namespace 和网络策略配置
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 4 hours
**Description**: 在 K8s 集群中创建 `precisionqa` Namespace，配置 NetworkPolicy 禁止跨环境访问，创建各引擎 ServiceAccount 和 RBAC Role。为后续所有服务部署提供隔离网络环境。

**Acceptance Criteria**:
- [ ] `precisionqa` Namespace 创建成功，各 ServiceAccount（api-service, coverage-engine, dep-engine）已创建
- [ ] NetworkPolicy 配置生效，跨 Namespace 直接 TCP 访问被拒绝
- [ ] RBAC Role 绑定成功，各服务账号权限验证通过

**Related Files**:
- `infrastructure/terraform/precision-qa/namespace.tf` (CREATE)
- `infrastructure/terraform/precision-qa/network-policy.tf` (CREATE)
- `infrastructure/terraform/precision-qa/rbac.tf` (CREATE)

**Commit Message**: `feat(infra): setup precision-qa k8s namespace, network policy and rbac`

**Dependencies**: None

---

### Task 0.2: 开发环境本地 Docker Compose 搭建
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 3 hours
**Description**: 编写 `docker-compose.dev.yml`，一键启动本地开发所需的 PostgreSQL、ClickHouse、Neo4j、Redis、Kafka 五个依赖服务，并提供初始化 Schema 脚本，让开发者无需连接远端环境即可本地开发调试。

**Acceptance Criteria**:
- [ ] `docker-compose up` 成功启动全部 5 个依赖服务（PostgreSQL/ClickHouse/Neo4j/Redis/Kafka）
- [ ] 初始化脚本执行后 Schema 和 Topic 全部就绪
- [ ] 从宿主机可连接各服务端口并执行基础读写操作

**Related Files**:
- `precision-qa/docker-compose.dev.yml` (CREATE)
- `precision-qa/scripts/init-dev-db.sh` (CREATE)
- `precision-qa/scripts/init-kafka-topics.sh` (CREATE)

**Commit Message**: `chore(dev): add docker-compose for local development dependencies`

**Dependencies**: None

---

### Task 0.3: 项目骨架和 CI 流水线初始化
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 4 hours
**Description**: 初始化 Go API 服务项目骨架（Go Modules + 目录结构）、React + TypeScript 前端骨架、Java Agent 项目骨架，配置 GitLab CI 流水线（lint → test → build → push）。

**Acceptance Criteria**:
- [ ] Go 服务 `go build` 成功，`go test ./...` 通过（空测试套件）
- [ ] React 前端 `npm run build` 成功
- [ ] GitLab CI 流水线在 Push 后自动触发并通过

**Related Files**:
- `precision-qa/master/` (CREATE)
- `precision-qa/frontend/` (CREATE)
- `precision-qa/agent-java/` (CREATE)
- `.gitlab-ci.yml` (UPDATE)

**Commit Message**: `feat(scaffold): initialize precision-qa service skeletons and ci pipeline`

**Dependencies**: None

---

### Task 0.4: 技术规格和 API 合约评审
**Status**: PENDING
**Priority**: MEDIUM
**Estimated Time**: 4 hours
**Description**: 组织 FIP 文档评审会议，评审内容：Neo4j Schema 设计、ClickHouse 表结构、REST API 合约（OpenAPI 3.0 草稿）、影响分析算法细节。评审结论写入 FIP 文档并更新状态为 Approved。

**Acceptance Criteria**:
- [ ] FIP 文档状态更新为 Approved（nishihong + techLead 双人签字）
- [ ] OpenAPI 3.0 Spec 草稿完成，关键接口参数和响应格式确认
- [ ] Neo4j Cypher Schema 经 techLead 评审确认无性能风险

**Related Files**:
- `docs/specs/precision_testing/03_FIP_Template.md` (UPDATE)
- `precision-qa/master/api/openapi.yaml` (CREATE)

**Commit Message**: `docs(spec): add openapi spec, mark fip as approved after review`

**Dependencies**: None

---

### Phase 0 Checkpoint

**Validation Criteria**:
- [ ] 所有 Phase 0 任务 COMPLETED
- [ ] 本地开发环境 `docker-compose up` 验证通过
- [ ] FIP 文档状态为 Approved，已双人评审（🔴 CRITICAL：必须在 Phase 1 开始前完成）

**Risk Review Questions**:
1. K8s 集群是否已就绪且 Namespace 权限已申请？ (YES/NO)
2. 本地 Docker 环境是否满足 Neo4j + ClickHouse 内存需求（建议 16GB+）？ (YES/NO)
3. 是否可以进入 Phase 1？ (YES/NO)

**Decision Point**: 若任何问题为 NO，解决阻塞后方可继续。

---

## Phase 1: Infrastructure Foundation

### Week 1: 存储基础设施部署

#### Task 1.1: PostgreSQL 部署与业务 Schema 初始化
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 6 hours
**Description**: 通过 Terraform + Helm Chart 在 dev 环境部署 PostgreSQL 16，执行业务数据库初始化 Schema（projects、builds、test_cases、api_tokens、users 等表），配置 Row-Level Security 实现多租户隔离。

**Acceptance Criteria**:
- [ ] PostgreSQL Pod 状态 Running，PVC 挂载持久化存储
- [ ] 业务 Schema（8 张核心表）创建成功，索引就绪
- [ ] Row-Level Security Policy 生效，跨 project_id 数据访问被拒绝
- [ ] 备份 CronJob 配置，每日自动备份验证

**Related Files**:
- `infrastructure/terraform/precision-qa/modules/postgresql/main.tf` (CREATE)
- `precision-qa/master/migrations/001_init_schema.sql` (CREATE)
- `precision-qa/master/migrations/002_rls_policy.sql` (CREATE)

**Commit Message**: `feat(infra): deploy postgresql with business schema and row-level security`

**Dependencies**: Phase 0 complete

**Implementation Notes**:
```bash
# 验证 PostgreSQL 部署
kubectl exec -n precisionqa deploy/postgresql -- psql -U precisionqa -c "\dt"
# 验证 RLS
psql -U project_user -c "SELECT * FROM builds WHERE project_id='other_project'" # Should return 0 rows
```

---

#### Task 1.2: ClickHouse 部署与 coverage_records 表初始化
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 6 hours
**Description**: 部署 ClickHouse 列存储数据库，创建 `coverage_records` 主表（MergeTree 引擎，按月分区，project_id + file_path + line_number 排序键），配置 TTL 365 天自动清理，验证批量写入性能。

**Acceptance Criteria**:
- [ ] ClickHouse Pod 状态 Running，`coverage_records` 表创建成功
- [ ] 插入 10 万条测试数据，查询按 project_id 聚合耗时 < 500ms
- [ ] TTL 策略配置验证（模拟过期数据）
- [ ] Kafka 到 ClickHouse 的 MaterializedView 或 Consumer 配置就绪

**Related Files**:
- `infrastructure/terraform/precision-qa/modules/clickhouse/main.tf` (CREATE)
- `precision-qa/scripts/clickhouse/init-tables.sql` (CREATE)

**Commit Message**: `feat(infra): deploy clickhouse with coverage_records table and ttl policy`

**Dependencies**: Task 1.1

---

#### Task 1.3: Neo4j 部署与依赖图 Schema 初始化
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 6 hours
**Description**: 部署 Neo4j 图数据库，创建 CodeUnit 节点和 TestCase 节点的约束（project_id + file_path 唯一约束），创建 DEPENDS_ON 和 COVERS 关系类型，建立复合索引支持图遍历查询。

**Acceptance Criteria**:
- [ ] Neo4j Pod 状态 Running，Browser 可访问
- [ ] 节点约束（CodeUnit 唯一约束）创建成功
- [ ] 复合索引（project_id + file_path）创建成功
- [ ] 插入 1000 节点 + 5000 边的测试图，BFS 3 层遍历耗时 < 1 秒

**Related Files**:
- `infrastructure/terraform/precision-qa/modules/neo4j/main.tf` (CREATE)
- `precision-qa/scripts/neo4j/init-schema.cypher` (CREATE)

**Commit Message**: `feat(infra): deploy neo4j with dependency graph schema and indexes`

**Dependencies**: Phase 0 complete

---

#### Task 1.4: Kafka + Redis 部署与 Topic 配置
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 4 hours
**Description**: 通过 Strimzi Operator 部署 Kafka（dev 单节点），创建核心 Topic：`precisionqa.coverage.raw`（覆盖率原始数据）和 `precisionqa.analysis.tasks`（分析任务队列）。部署 Redis 用于缓存，配置最大内存和 LRU 淘汰策略。

**Acceptance Criteria**:
- [ ] Kafka Broker 就绪，两个 Topic 创建成功，分区数和副本数配置正确
- [ ] Redis Pod 就绪，maxmemory 和 maxmemory-policy 配置验证
- [ ] 生产 100 条消息到 `precisionqa.coverage.raw`，消费验证通过

**Related Files**:
- `infrastructure/terraform/precision-qa/modules/kafka/main.tf` (CREATE)
- `infrastructure/terraform/precision-qa/modules/redis/main.tf` (CREATE)

**Commit Message**: `feat(infra): deploy kafka with topics and redis with lru eviction policy`

**Dependencies**: Task 1.1

---

### Week 2: 核心引擎开发

#### Task 1.5: JaCoCo 覆盖率数据解析和 ClickHouse 写入 Pipeline
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 3 days
**Description**: 实现 JaCoCo .exec 文件解析器（Go）：读取二进制格式数据 → 解析行/分支/方法覆盖信息 → 标准化为 CoverageRecord 结构体 → 批量写入 ClickHouse。支持 Kafka 异步写入模式和同步直写模式。

**Acceptance Criteria**:
- [ ] 解析真实 JaCoCo .exec 文件（至少 1000 行覆盖数据），结果与 JaCoCo HTML 报告一致
- [ ] 批量写入 ClickHouse，10k 条/批，写入耗时 < 2 秒
- [ ] Kafka Consumer 正常消费 `precisionqa.coverage.raw`，写入 ClickHouse
- [ ] 单元测试覆盖：解析器边界条件（空文件、大文件、多 ClassLoader）

**Related Files**:
- `precision-qa/master/app/engines/coverage/jacoco_parser.go` (CREATE)
- `precision-qa/master/app/engines/coverage/clickhouse_writer.go` (CREATE)
- `precision-qa/master/app/engines/coverage/kafka_consumer.go` (CREATE)
- `precision-qa/master/app/engines/coverage/jacoco_parser_test.go` (CREATE)

**Commit Message**: `feat(engine): implement jacoco coverage parser and clickhouse batch writer`

**Dependencies**: Task 1.2, Task 1.4

---

#### Task 1.6: Istanbul/V8 覆盖率解析和标准化
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 2 days
**Description**: 实现 Istanbul V8 Coverage 格式解析器（Go）：读取 JSON 格式覆盖率数据 → Source Map 还原（通过 Node.js 子进程）→ 标准化为 CoverageRecord → 复用 ClickHouse 写入 Pipeline。

**Acceptance Criteria**:
- [ ] 解析 Jest/Mocha 生成的 V8 Coverage JSON，行号经 Source Map 还原正确
- [ ] 标准化后数据与 Java 覆盖率数据 Schema 一致（同一 ClickHouse 表）
- [ ] 单元测试覆盖 Source Map 还原边界条件

**Related Files**:
- `precision-qa/master/app/engines/coverage/istanbul_parser.go` (CREATE)
- `precision-qa/master/app/engines/coverage/istanbul_parser_test.go` (CREATE)

**Commit Message**: `feat(engine): implement istanbul/v8 coverage parser with source map resolution`

**Dependencies**: Task 1.5

---

#### Task 1.7: Java 项目 AST 静态依赖图构建
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 4 days
**Description**: 实现 Java 静态依赖分析器（Go 调用 JavaParser 或解析 `.class` 文件）：解析 Java 源文件 import 语句和方法调用 → 构建模块/类/方法级有向依赖图 → 写入 Neo4j。支持增量更新（仅处理 PR 变更文件）。

**Acceptance Criteria**:
- [ ] 分析真实 Java Spring Boot 项目（1000+ 类），依赖图节点和边数量正确
- [ ] 增量分析 10 个变更文件，完成时间 < 30 秒
- [ ] Neo4j 中 DEPENDS_ON 关系查询 Cypher 验证通过
- [ ] 单元测试：解析循环依赖、内部类、Lambda 等边界条件

**Related Files**:
- `precision-qa/master/app/engines/depgraph/java_ast_analyzer.go` (CREATE)
- `precision-qa/master/app/engines/depgraph/neo4j_writer.go` (CREATE)
- `precision-qa/master/app/engines/depgraph/java_ast_analyzer_test.go` (CREATE)

**Commit Message**: `feat(engine): implement java ast dependency graph builder with neo4j storage`

**Dependencies**: Task 1.3

---

#### Task 1.8: JS/TS 项目 AST 依赖图构建
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 3 days
**Description**: 实现 TypeScript/JavaScript AST 依赖分析器（Node.js + @typescript-eslint/parser，Go 通过子进程调用）：解析 import/require 语句和函数调用 → 构建模块级依赖图 → 写入 Neo4j（复用 neo4j_writer.go）。

**Acceptance Criteria**:
- [ ] 分析真实 TypeScript 前端项目（500+ 组件），依赖图正确
- [ ] 支持 ESM（import/export）和 CJS（require/module.exports）两种格式
- [ ] 增量分析 10 个变更文件，完成时间 < 20 秒
- [ ] 单元测试覆盖动态 import、re-export 等边界条件

**Related Files**:
- `precision-qa/master/app/engines/depgraph/ts_ast_analyzer.js` (CREATE)
- `precision-qa/master/app/engines/depgraph/ts_bridge.go` (CREATE)
- `precision-qa/master/app/engines/depgraph/ts_ast_analyzer_test.js` (CREATE)

**Commit Message**: `feat(engine): implement typescript/javascript ast dependency graph builder`

**Dependencies**: Task 1.7

---

#### Task 1.9: 变更影响分析引擎
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 4 days
**Description**: 实现核心影响分析引擎：接收 git diff → 解析变更文件和方法列表 → 在 Neo4j 执行 BFS 遍历（深度 3）查询受影响模块 → 计算风险评分（圈复杂度 × 历史缺陷密度 × 变更规模）→ 查询 ClickHouse 关联测试用例 → 返回影响分析结果。

**Acceptance Criteria**:
- [ ] 给定真实 git diff（20 个文件变更），影响分析结果正确（人工核验）
- [ ] 10 万节点 Neo4j 图，影响分析 P99 < 10 秒
- [ ] 风险评分计算逻辑单元测试通过（至少 10 个测试场景）
- [ ] Redis 缓存生效：相同 diff hash 第二次请求 < 100ms

**Related Files**:
- `precision-qa/master/app/engines/impact/impact_analyzer.go` (CREATE)
- `precision-qa/master/app/engines/impact/risk_scorer.go` (CREATE)
- `precision-qa/master/app/engines/impact/git_diff_parser.go` (CREATE)
- `precision-qa/master/app/engines/impact/impact_analyzer_test.go` (CREATE)

**Commit Message**: `feat(engine): implement change impact analysis with neo4j traversal and risk scoring`

**Dependencies**: Task 1.7, Task 1.8, Task 1.5

---

#### Task 1.10: 规则引擎测试用例推荐
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 3 days
**Description**: 基于影响分析结果实现规则引擎推荐：查询覆盖影响模块的测试用例集合 → 按置信度分级过滤（PR 90% / Staging 95% / Release 100%）→ 按测试类型分组 → 计算执行量削减率 → 返回推荐结果。

**Acceptance Criteria**:
- [ ] 推荐结果包含：用例 ID、用例名、类型（unit/integration/e2e）、覆盖变更代码行数、置信度
- [ ] 三种置信度阈值（90/95/100）切换验证通过
- [ ] 推荐 API P99 < 5 秒（含影响分析时间，Redis 缓存命中时 < 1 秒）
- [ ] 规则引擎召回率验证：推荐集覆盖 100% 变更相关测试用例

**Related Files**:
- `precision-qa/master/app/engines/recommend/rule_engine.go` (CREATE)
- `precision-qa/master/app/engines/recommend/confidence_filter.go` (CREATE)
- `precision-qa/master/app/engines/recommend/rule_engine_test.go` (CREATE)

**Commit Message**: `feat(engine): implement rule-based test recommendation engine with confidence levels`

**Dependencies**: Task 1.9

---

### Phase 1 Checkpoint

**Validation Criteria**:
- [ ] 所有存储服务（PostgreSQL/ClickHouse/Neo4j/Redis/Kafka）在 dev 环境健康运行
- [ ] JaCoCo + Istanbul 覆盖率数据成功写入 ClickHouse，可查询
- [ ] Java + JS/TS 依赖图成功写入 Neo4j，图遍历查询正常
- [ ] 端到端链路验证：给定 git diff → 影响分析 → 推荐结果可返回

**Risk Review Questions**:
1. Neo4j 图遍历性能是否达标（真实项目 P99 < 10s）？ (YES/NO)
2. 覆盖率解析准确性是否与 JaCoCo HTML 报告一致？ (YES/NO)
3. 是否可以进入 Phase 2（API 和 CI 集成）？ (YES/NO)

---

## Phase 2: Multi-Environment Deployment

### Week 3: Dev 和 Test 环境

#### Task 2.1: Go API 服务实现和 Dev 部署
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 3 days
**Description**: 实现 Go API 服务核心路由（覆盖率上报、影响分析触发、推荐结果查询、项目管理），集成 JWT 认证中间件、API Token 认证、Prometheus 指标暴露，部署至 dev 环境。

**Acceptance Criteria**:
- [ ] `terraform apply` 成功，API 服务 Pod 运行正常
- [ ] `GET /api/v1/health` 返回 HTTP 200
- [ ] `POST /api/v1/coverage/upload` 成功接收 JaCoCo 数据并写入 Kafka
- [ ] `POST /api/v1/analysis/impact` 成功触发影响分析并返回结果
- [ ] `POST /api/v1/recommend/testcases` 成功返回推荐结果
- [ ] Prometheus 指标在 `/api/v1/metrics` 正常暴露

**Related Files**:
- `precision-qa/master/app/main.go` (CREATE)
- `precision-qa/master/app/routers/coverage.go` (CREATE)
- `precision-qa/master/app/routers/analysis.go` (CREATE)
- `precision-qa/master/app/routers/recommend.go` (CREATE)
- `infrastructure/terraform/precision-qa/environments/dev/main.tf` (UPDATE)

**Commit Message**: `feat(api): implement core api service with coverage, analysis and recommend endpoints`

**Dependencies**: Phase 1 complete

---

#### Task 2.2: Deploy to Test Environment
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 1 day
**Description**: 将 dev 验证通过的基础设施和 API 服务部署至 test 环境，执行集成测试套件，验证全链路数据流

**Acceptance Criteria**:
- [ ] 所有 dev 验收标准在 test 环境通过
- [ ] 集成测试套件（testcontainers）全部通过
- [ ] 跨环境数据隔离验证：test 环境项目数据不可从 dev 环境访问
- [ ] 全链路集成测试通过：JaCoCo 上报 → 影响分析 → 推荐结果

**Related Files**:
- `infrastructure/terraform/precision-qa/environments/test/terraform.tfvars` (UPDATE)

**Commit Message**: `deploy: apply precision-qa infrastructure to test environment`

**Dependencies**: Task 2.1

---

### Week 4: Staging 和生产就绪

#### Task 2.3: React Web Console 开发和 Staging 部署
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 3 days
**Description**: 实现 Web Console 核心页面：项目覆盖率看板（折线趋势图）、影响分析详情（受影响模块列表 + 风险评分）、推荐结果展示（测试集列表 + 削减率）、覆盖率报告（行/分支/方法三级视图）。

**Acceptance Criteria**:
- [ ] 所有 4 个核心页面正常渲染，数据来自真实 API
- [ ] Web Console P95 加载时间 < 2 秒（Lighthouse CI 验证）
- [ ] 响应式布局在 1280px 和 1920px 分辨率正常显示
- [ ] Staging 环境部署成功，3 个种子项目数据正常展示

**Related Files**:
- `precision-qa/frontend/src/pages/CoverageDashboard.tsx` (CREATE)
- `precision-qa/frontend/src/pages/ImpactAnalysis.tsx` (CREATE)
- `precision-qa/frontend/src/pages/RecommendResult.tsx` (CREATE)
- `precision-qa/frontend/src/pages/CoverageReport.tsx` (CREATE)
- `infrastructure/terraform/precision-qa/environments/staging/terraform.tfvars` (UPDATE)

**Commit Message**: `feat(frontend): implement coverage dashboard, impact analysis and recommend pages`

**Dependencies**: Task 2.2

---

#### Task 2.4: Jenkins Plugin 和 GitLab CI 集成
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 3 days
**Description**: 开发 Jenkins Plugin（Java）：在 Post-Build 阶段上报 JaCoCo 覆盖率数据、触发影响分析、获取推荐结果并设置 Build 变量供后续 Stage 使用。同时提供 GitLab CI 集成脚本（Shell），功能等价于 Jenkins Plugin。

**Acceptance Criteria**:
- [ ] Jenkins Plugin 安装成功，在种子项目 Pipeline 中配置生效
- [ ] PR 触发后：覆盖率数据上报 → 影响分析 → 推荐结果 → CI 变量注入，全链路 < 2 分钟
- [ ] 覆盖率下降时 Jenkins Build 标记失败（CI 门禁生效）
- [ ] GitLab CI 集成脚本在种子项目验证通过

**Related Files**:
- `precision-qa/ci-plugin/jenkins/src/main/java/PrecisionQAPlugin.java` (CREATE)
- `precision-qa/ci-plugin/gitlab/precision-qa.sh` (CREATE)

**Commit Message**: `feat(ci): implement jenkins plugin and gitlab ci integration script`

**Dependencies**: Task 2.1

---

#### Task 2.5: Deploy to Production Environment
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 1 day
**Description**: 将经过 Staging 验证的 PrecisionQA 平台部署至生产环境，配置高可用（API 服务 3 副本，Neo4j 读副本，ClickHouse 双分片）

**Acceptance Criteria**:
- [ ] 所有 Staging 验收标准在 Prod 通过
- [ ] 高可用验证：模拟 1 个 API Pod 宕机，服务不中断
- [ ] 监控 Dashboard 上线，Prometheus 告警规则生效
- [ ] 生产环境 Alert 测试：手动触发告警条件，Slack 通知正常到达

**Related Files**:
- `infrastructure/terraform/precision-qa/environments/prod/terraform.tfvars` (UPDATE)

**Commit Message**: `deploy: apply precision-qa to production with high availability configuration`

**Dependencies**: Task 2.3, Task 2.4
**Approval Required**: nishihong + techLead 双人审批（🔴 生产部署必须双人确认）

**Rollback Plan**:
```bash
# 回滚 API 服务
helm rollback precision-qa-api -n precisionqa
# 验证
kubectl rollout status deployment/precision-qa-api -n precisionqa
```

---

### Phase 2 Checkpoint

**Validation Criteria**:
- [ ] 所有 4 个环境（dev/test/staging/prod）服务健康
- [ ] Jenkins + GitLab CI 在种子项目的门禁功能验证通过
- [ ] 生产环境 7 天无 P1 告警

**Risk Review Questions**:
1. 生产环境高可用配置是否经过故障演练验证？ (YES/NO)
2. 回滚流程是否经过 Staging 测试？ (YES/NO)
3. 是否可以进入 Phase 3（集成测试验证）？ (YES/NO)

---

## Phase 3: Integration

### Week 5: 端到端集成验证

#### Task 3.1: 全链路 E2E 集成验证（种子项目）
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 2 days
**Description**: 在 3 个内部种子项目（1 个 Java Spring Boot + 1 个 TypeScript React + 1 个混合项目）上进行全链路验证：接入 CI Plugin → 真实 PR 触发 → 覆盖率采集 → 影响分析 → 推荐结果 → CI 门禁决策。与人工判断对比推荐准确性。

**Acceptance Criteria**:
- [ ] 3 个种子项目覆盖率数据采集成功率 ≥ 99.9%（连续 5 次 CI 触发）
- [ ] 规则引擎推荐结果与人工判断用例集一致性 ≥ 90%
- [ ] 测试执行量削减率 ≥ 50%（相比全量回归）
- [ ] 影响分析 P99 在真实项目中 < 10 秒

**Related Files**:
- `precision-qa/e2e-tests/seed-project-java/` (CREATE)
- `precision-qa/e2e-tests/seed-project-ts/` (CREATE)

**Commit Message**: `test: add e2e integration validation for seed projects`

**Dependencies**: Phase 2 complete

---

#### Task 3.2: 回归测试套件执行
**Status**: PENDING
**Priority**: MEDIUM
**Estimated Time**: 1 day
**Description**: 在 dev、test、staging 三个环境分别执行完整回归测试套件，验证无功能退化，生成测试报告并归档

**Acceptance Criteria**:
- [ ] 所有环境回归测试通过率 100%
- [ ] 与 Phase 1 基准性能指标相比无退化（影响分析延迟、覆盖率写入吞吐）
- [ ] 测试报告生成并上传至 GitLab CI Artifact

**Related Files**:
- `precision-qa/tests/regression/` (REFERENCE)

**Commit Message**: `test: execute full regression suite across environments`

**Dependencies**: Task 3.1

---

### Phase 3 Checkpoint

**Validation Criteria**:
- [ ] E2E 集成测试全部通过
- [ ] 种子项目真实验证：削减率 ≥ 50%，推荐一致性 ≥ 90%
- [ ] 回归测试全部通过，性能无退化

---

## Phase 4: Monitoring and Documentation

### Week 6: 监控和文档

#### Task 4.1: Grafana Dashboard 和告警规则配置
**Status**: PENDING
**Priority**: HIGH
**Estimated Time**: 2 days
**Description**: 创建 PrecisionQA 平台 Grafana Dashboard（6 个 Panel：覆盖率写入速率、影响分析 P99、Kafka Lag、Neo4j 查询耗时、API 错误率、推荐削减率趋势），配置 4 条 Prometheus 告警规则，测试 Slack 告警路由。

**Acceptance Criteria**:
- [ ] Grafana Dashboard 包含 6 个核心 Panel，数据来自真实 Prometheus 指标
- [ ] 4 条告警规则（CoverageWriteFailure/ImpactLatencyHigh/KafkaLagHigh/Neo4jDisk）配置生效
- [ ] 手动触发告警条件，Slack #precisionqa-alerts 收到通知 < 2 分钟
- [ ] Dashboard 分享给全团队可访问

**Related Files**:
- `precision-qa/monitoring/grafana-dashboard.json` (CREATE)
- `precision-qa/monitoring/alert-rules.yaml` (CREATE)

**Commit Message**: `feat(monitoring): add grafana dashboard and prometheus alert rules for precision-qa`

**Dependencies**: Phase 3 complete

---

#### Task 4.2: 运维手册和接入指南文档
**Status**: PENDING
**Priority**: MEDIUM
**Estimated Time**: 2 days
**Description**: 编写面向运维和开发团队的文档：Java/JS/TS 项目接入指南、CI Plugin 配置手册、平台运维手册（常见故障处理、数据库备份恢复、扩容操作）、API 参考文档（基于 OpenAPI Spec 生成）。

**Acceptance Criteria**:
- [ ] Java 接入指南：包含 JaCoCo Agent 配置示例，新手可在 30 分钟内完成接入
- [ ] Jenkins Plugin 配置手册：包含截图和配置示例
- [ ] 运维手册：覆盖 5 个常见故障场景的处理流程
- [ ] 文档经 techLead 评审确认准确性

**Related Files**:
- `docs/precision_testing/java-integration-guide.md` (CREATE)
- `docs/precision_testing/jenkins-plugin-guide.md` (CREATE)
- `docs/precision_testing/ops-runbook.md` (CREATE)

**Commit Message**: `docs: add integration guides and operational runbook for precision-qa`

**Dependencies**: Task 4.1

---

#### Task 4.3: Phase 1 MVP 交付总结报告
**Status**: PENDING
**Priority**: LOW
**Estimated Time**: 4 hours
**Description**: 编写 MVP 交付总结：实际交付功能 vs 计划功能对比、关键指标达成情况（削减率/准确率/性能）、遇到的主要问题和解决方案、Phase 2 ML 增强的优先建议。

**Acceptance Criteria**:
- [ ] 报告包含量化指标对比（目标 vs 实际）
- [ ] 种子项目验证数据已归档（削减率、推荐准确率、性能数据）
- [ ] Phase 2 路线图建议经产品经理确认
- [ ] 报告分享给管理层

**Related Files**:
- `docs/precision_testing/phase1-delivery-report.md` (CREATE)

**Commit Message**: `docs: add phase1 mvp delivery report with metrics and phase2 roadmap`

**Dependencies**: Task 4.2

---

### Phase 4 Checkpoint

**Validation Criteria**:
- [ ] Grafana Dashboard 数据正常，告警规则已测试
- [ ] 全部文档完成并经评审
- [ ] Phase 1 MVP 交付报告发送至管理层

---

## Summary Statistics

| Phase | Tasks | Estimated Time | Actual Time | Status |
|-------|-------|----------------|-------------|--------|
| Phase 0: Pre-Development Setup | 4 | 15 hours | - | PENDING |
| Phase 1: Infrastructure Foundation | 10 | 30 days | - | PENDING |
| Phase 2: Multi-Environment Deployment | 5 | 9 days | - | PENDING |
| Phase 3: Integration | 2 | 3 days | - | PENDING |
| Phase 4: Monitoring and Documentation | 3 | 4.5 days | - | PENDING |
| **Total** | **24** | **约 12 周** | **-** | **PENDING** |

---

## Critical Path

1. Task 0.1: K8s Namespace 配置 -> Task 1.1: PostgreSQL 部署
2. Task 1.1 -> Task 1.2: ClickHouse 部署
3. Task 1.3: Neo4j 部署 -> Task 1.7: Java 依赖图分析
4. Task 1.7 -> Task 1.9: 影响分析引擎
5. Task 1.9 + Task 1.5 -> Task 1.10: 规则引擎推荐
6. Phase 1 complete -> Task 2.1: API 服务
7. Task 2.1 -> Task 2.4: CI Plugin
8. Task 2.4 + Task 2.3 -> Task 2.5: 生产部署（🔴 需双人审批）
9. Task 2.5 -> Task 3.1: E2E 集成验证
10. Task 3.1 -> Task 4.1: 监控配置

**Critical Path Duration**: 约 55 个工作日（含并行约 12 周）

---

## Risk Mitigation

### High Risk Tasks

1. **Task 1.9: 变更影响分析引擎**
   - **Risk**: Neo4j 图遍历在真实大型项目中超过 10 秒性能目标
   - **Probability**: MEDIUM
   - **Impact**: HIGH
   - **Mitigation**: 提前用真实项目数据压测 Neo4j；Redis 缓存热点路径
   - **Fallback Plan**: 降级为文件级依赖分析，精度降低但性能可控
   - **Owner**: nishihong

2. **Task 2.5: 生产部署（🔴 必须双人审批）**
   - **Risk**: 生产数据库部署失败或数据初始化错误
   - **Probability**: LOW
   - **Impact**: HIGH
   - **Mitigation**: Staging 完整演练；Terraform Plan 双人审查；备份就绪
   - **Fallback Plan**: 立即执行 Helm rollback，恢复 < 10 分钟
   - **Owner**: nishihong + techLead

3. **Task 3.1: 种子项目 E2E 验证**
   - **Risk**: 推荐准确性低于 90% 目标，需要调优规则引擎
   - **Probability**: MEDIUM
   - **Impact**: HIGH
   - **Mitigation**: 提前与种子项目负责人对齐预期，收集历史 PR 数据做离线验证
   - **Fallback Plan**: 调整置信度阈值配置，延长验证周期
   - **Owner**: nishihong

### Medium Risk Tasks

1. **Task 1.7: Java AST 依赖图构建**
   - **Risk**: 复杂 Java 项目（内部类、注解处理器）解析错误率高
   - **Mitigation**: 优先覆盖常见场景，异常情况跳过并记录日志
   - **Owner**: nishihong

2. **Task 4.2: 接入指南文档**
   - **Risk**: 文档与实际接入流程不一致，导致新项目接入困难
   - **Mitigation**: 文档完成后由未参与开发的人员执行接入验证
   - **Owner**: nishihong

---

## Automatic Execution Statistics

- **Total Tasks**: 24
- **Completed**: 0
- **In Progress**: 0
- **Pending**: 24
- **Blocked**: 0
- **Cancelled**: 0
- **Estimated Total Time**: 约 255 工作小时（约 12 周）
- **Actual Elapsed Time**: 0 hours
- **Current Progress**: 0%

---

## Quick Reference Commands

### Daily Workflow
```bash
# 启动本地开发环境
cd precision-qa
docker-compose -f docker-compose.dev.yml up -d
# 运行 Go API 服务测试
go test ./...
# 运行前端开发服务器
cd frontend && npm run dev
```

### Debugging
```bash
# 查看 Neo4j 依赖图节点数
kubectl exec -n precisionqa deploy/neo4j -- cypher-shell "MATCH (n:CodeUnit) RETURN count(n)"
# 查看 ClickHouse 覆盖率记录数
kubectl exec -n precisionqa deploy/clickhouse -- clickhouse-client --query "SELECT count() FROM precisionqa.coverage_records"
# 查看 Kafka Topic 积压
kubectl exec -n precisionqa deploy/kafka -- kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group coverage-aggregator
```

### Git Workflow
```bash
# 每个 Task 完成后
git add [specific-files]
git commit -m "type(scope): conventional commit message"
git push origin feature_nishihong
```

---

*Last Updated: 2026-04-25*
*Project Status: PENDING*
*Automatic Execution Mode: Enabled*
*Next Milestone: Phase 0 完成（FIP 评审 + 本地环境搭建）*
