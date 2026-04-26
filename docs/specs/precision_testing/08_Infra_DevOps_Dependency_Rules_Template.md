# Infrastructure & DevOps Dependency Rules - PrecisionQA 精准测试平台

**Document ID**: DEPS_PRECISION_QA

**Issue**: #001 - PrecisionQA 精准测试平台建设

**Created**: 2026-04-25

**Branch**: feature_nishihong

**Status**: Approved

---

## Table of Contents

- [Section 1: Overview](#section-1-overview)
- [Section 2: Environment Dependency Rules](#section-2-environment-dependency-rules)
- [Section 3: Infrastructure Component Dependencies](#section-3-infrastructure-component-dependencies)
- [Section 4: Cross-Service Dependency Rules](#section-4-cross-service-dependency-rules)
- [Section 5: Deployment Blocking Rules](#section-5-deployment-blocking-rules)
- [Section 6: Naming & Tagging Dependencies](#section-6-naming--tagging-dependencies)
- [Section 7: Validation Checklists](#section-7-validation-checklists)
- [Section 8: Common Patterns](#section-8-common-patterns)

---

## Section 1: Overview

### Purpose

本文档定义 PrecisionQA 精准测试平台基础设施部署、服务上线和环境推进的依赖规则。依赖规则确保以下三点：资源按正确顺序创建（存储层 → 引擎层 → API 层 → 接入层）、分析引擎通过批准的内部接口通信（不直接访问其他引擎的数据库）、部署在前置条件未满足时被自动阻塞。

### Scope

| Aspect | Coverage |
|--------|----------|
| **Project** | PrecisionQA 精准测试平台 |
| **Teams** | 平台架构团队（nishihong）、基础设施团队 |
| **Environments** | dev, test, staging, prod |
| **IaC Tool** | Terraform + Helm |
| **CI/CD Platform** | GitLab CI |
| **Cloud Provider** | 私有化 Kubernetes 集群 |

### Related Documents

| Document | ID | Relationship |
|----------|----|--------------|
| GAP Analysis | GAP_PRECISION_QA | 基线和差距识别 |
| Requirements Spec | REQ_PRECISION_QA | 功能和非功能需求 |
| Feature Implementation Plan | FIP_PRECISION_QA | 架构决策记录 |

---

## Section 2: Environment Dependency Rules

### 2.1 Environment Promotion Order

基础设施变更必须遵循以下推进路径，跳过环境需要 nishihong 显式批准。

```
                     +-------+
                     |  dev  |   <-- 所有变更从 dev 开始
                     +---+---+
                         |
                         v
                     +-------+
                     | test  |   <-- 集成测试（全链路覆盖率采集→分析→推荐验证）
                     +---+---+
                         |
                         v
                     +---------+
                     | staging |   <-- 生产镜像规格，种子项目真实验证
                     +----+----+
                          |
                          v
                     +-------+
                     | prod  |   <-- 生产发布（需 nishihong + techLead 双人审批）
                     +-------+
```

**Promotion Rules**:

1. 没有 test 环境的全链路集成测试通过，不得推进到 staging
2. 没有 staging 环境的种子项目验证通过（覆盖率采集成功率 ≥ 99.9%），不得推进到 prod
3. Hotfix 路径：`dev → staging → prod`，需在 24 小时内完成 PIR（事故后复盘）

### 2.2 Environment Isolation Rules

1. **网络隔离**: 每个环境使用独立 K8s Namespace（`precisionqa-dev` / `precisionqa-test` / `precisionqa-staging` / `precisionqa`），NetworkPolicy 禁止跨 Namespace Pod 直连
2. **数据隔离**: ClickHouse 按 `(project_id, environment)` 双维度分区；PostgreSQL 按 `environment` Tag 启用 Row-Level Security；不同环境的覆盖率数据物理隔离
3. **状态隔离**: Terraform state 按环境独立存储：`precision-qa-tfstate/{project}/{environment}/terraform.tfstate`
4. **Secret 隔离**: 每个环境有独立的数据库密码和 API Token，无跨环境共享凭证
5. **DNS 隔离**: `api.precisionqa.dev.internal` / `api.precisionqa.test.internal` / `api.precisionqa.staging.internal` / `api.precisionqa.internal`
6. **日志隔离**: 各环境 ClickHouse 和 PostgreSQL 独立部署，日志 Namespace Tag 区分，集中日志平台仅通过只读 ServiceAccount 访问

### 2.3 Per-Environment Configuration

| Env | K8s Namespace | PostgreSQL DB | ClickHouse DB | Neo4j Namespace | Kafka Cluster | State Bucket |
|-----|---------------|--------------|---------------|-----------------|---------------|--------------|
| dev | `precisionqa-dev` | `precisionqa_dev` | `precisionqa_dev` | `precisionqa-dev` | `kafka-dev` | `pqa-tfstate/dev` |
| test | `precisionqa-test` | `precisionqa_test` | `precisionqa_test` | `precisionqa-test` | `kafka-test` | `pqa-tfstate/test` |
| staging | `precisionqa-staging` | `precisionqa_staging` | `precisionqa_staging` | `precisionqa-staging` | `kafka-staging` | `pqa-tfstate/staging` |
| prod | `precisionqa` | `precisionqa_prod` | `precisionqa_prod` | `precisionqa` | `kafka-prod` | `pqa-tfstate/prod` |

---

## Section 3: Infrastructure Component Dependencies

### 3.1 Dependency Graph

```
Phase 1 (存储层)             Phase 2 (引擎层)            Phase 3 (接入层)
+------------------+        +------------------+        +------------------+
|   PostgreSQL     |------->| 覆盖率聚合引擎    |------->|   Go API 服务     |
+------------------+        +------------------+        +------------------+
+------------------+        +------------------+                |
|   ClickHouse     |------->| 依赖图引擎        |                v
+------------------+        +------------------+        +------------------+
+------------------+        +------------------+        |   React Frontend  |
|   Neo4j          |------->| 影响分析引擎      |        +------------------+
+------------------+        +------------------+        +------------------+
+------------------+        +------------------+        |   CI Plugin       |
|   Redis          |------->| 推荐引擎          |        | Jenkins/GitLab    |
+------------------+        +------------------+        +------------------+
+------------------+
|   Kafka          |
+------------------+
```

### 3.2 Component Dependency Matrix

| Component | Depends On | Blocks | TF Module Path |
|-----------|-----------|--------|----------------|
| PostgreSQL | K8s Namespace, StorageClass | API 服务（业务元数据） | `modules/postgresql/` |
| ClickHouse | K8s Namespace, StorageClass | 覆盖率聚合引擎（写入）、API 服务（查询） | `modules/clickhouse/` |
| Neo4j | K8s Namespace, StorageClass | 依赖图引擎、影响分析引擎 | `modules/neo4j/` |
| Redis | K8s Namespace | 推荐引擎（缓存）、影响分析引擎（结果缓存） | `modules/redis/` |
| Kafka | K8s Namespace, Zookeeper/KRaft | 覆盖率聚合引擎（消费）、API 服务（生产） | `modules/kafka/` |
| 覆盖率聚合引擎 | ClickHouse, Kafka, Redis | API 覆盖率查询 | `modules/coverage-engine/` |
| 依赖图引擎 | Neo4j, Redis | 影响分析引擎（图数据源） | `modules/dep-engine/` |
| 影响分析引擎 | Neo4j, ClickHouse, Redis | 推荐引擎（影响范围输入）、API | `modules/impact-engine/` |
| 推荐引擎 | ClickHouse, Redis | API 推荐接口 | `modules/recommend-engine/` |
| Go API 服务 | PostgreSQL, ClickHouse, Kafka, Redis | CI Plugin（Webhook 调用目标） | `modules/api-service/` |
| React Frontend | Go API 服务 | 终端用户访问 | `modules/frontend/` |
| Jenkins Plugin | Go API 服务（覆盖率上报+推荐 API） | CI 质量门禁决策 | `ci-plugin/jenkins/` |

### 3.3 Terraform Module Dependencies

```
infrastructure/terraform/precision-qa/
+-- environments/
|   +-- dev/
|   |   +-- main.tf          <-- Root module (dev)
|   |   +-- variables.tf
|   |   +-- terraform.tfvars
|   |   +-- backend.tf
|   +-- test/
|   +-- staging/
|   +-- prod/
+-- modules/
|   +-- postgresql/           <-- Phase 1 存储层
|   +-- clickhouse/           <-- Phase 1 存储层
|   +-- neo4j/                <-- Phase 1 存储层
|   +-- redis/                <-- Phase 1 存储层
|   +-- kafka/                <-- Phase 1 存储层
|   +-- coverage-engine/      <-- Phase 2 引擎层
|   +-- dep-engine/           <-- Phase 2 引擎层
|   +-- impact-engine/        <-- Phase 2 引擎层
|   +-- recommend-engine/     <-- Phase 2 引擎层
|   +-- api-service/          <-- Phase 3 接入层
|   +-- frontend/             <-- Phase 3 接入层
|   +-- ingress/              <-- Phase 3 接入层
+-- shared/
    +-- namespace.tf
    +-- network-policy.tf
    +-- rbac.tf
    +-- serviceaccounts.tf
```

### 3.4 Resource Creation Order

**Phase 1 — 存储层（无依赖，可部分并行）**

1. K8s Namespace + NetworkPolicy + ServiceAccount + RBAC（必须最先，所有服务依赖）
2. Redis（依赖最少，最先就绪）
3. PostgreSQL（业务元数据，API 服务强依赖）
4. Neo4j（依赖图存储，引擎层强依赖）
5. ClickHouse（覆盖率时序，引擎层强依赖）
6. Kafka（消息队列，覆盖率引擎依赖；KRaft 模式无需 Zookeeper）

**Phase 2 — 引擎层（依赖 Phase 1 全部就绪）**

7. 依赖图引擎（覆盖率聚合引擎无依赖关系，可并行）
8. 覆盖率聚合引擎
9. 影响分析引擎（依赖依赖图引擎就绪，因需查询已建好的依赖图）
10. 推荐引擎（依赖影响分析引擎）
11. 数据库 Schema 初始化（PostgreSQL / ClickHouse / Neo4j 初始化脚本）

**Phase 3 — 接入层（依赖 Phase 2 全部引擎就绪）**

12. Go API 服务
13. React Frontend
14. K8s Ingress（TLS 证书 + 域名路由）
15. CI Plugin（Jenkins Plugin 安装 / GitLab CI 脚本配置）

**Phase 4 — 验证（依赖 Phase 3 全部就绪）**

16. 端到端健康检查验证
17. DNS 解析和 TLS 证书验证
18. 覆盖率采集全链路冒烟测试
19. 影响分析和推荐功能验证

---

## Section 4: Cross-Service Dependency Rules

### 4.1 Shared Infrastructure Rules

| Shared Resource | Owner | Change Approval | Impact Scope |
|-----------------|-------|-----------------|--------------|
| K8s Namespace + NetworkPolicy | 基础设施团队 | nishihong + techLead 双人审批 | precisionqa 内所有服务 |
| Neo4j（依赖图） | 平台架构团队 | nishihong | 依赖图引擎、影响分析引擎 |
| ClickHouse（覆盖率数据） | 平台架构团队 | nishihong | 覆盖率聚合引擎、推荐引擎、API 服务 |
| Kafka（消息总线） | 平台架构团队 | nishihong + techLead | 覆盖率聚合引擎、API 服务 |
| PostgreSQL（业务元数据） | 平台架构团队 | nishihong | API 服务 |

**Rules**:

1. 存储层（PostgreSQL/ClickHouse/Neo4j）变更需要最少 **2 人** 审批（含架构负责人）
2. 存储层变更必须在维护窗口执行：每周三晚 22:00-00:00（北京时间），或业务低峰期
3. 所有存储层变更前必须有回滚方案文档

### 4.2 Service-to-Service Communication Rules

```
                   +-------------------+
                   |   REST API / CLI  |
                   |   (外部接入点)    |
                   +--------+----------+
                            |
             +--------------+--------------+
             |                             |
     +-------+--------+          +---------+------+
     | Coverage Engine|          | Impact Engine  |
     | (写入覆盖率)   |          | (查询依赖图)   |
     +-------+--------+          +---------+------+
             |                             |
             v                             v
     +-------+--------+          +---------+------+
     | ClickHouse      |          | Neo4j          |
     | (覆盖率数据)   |          | (依赖关系图)   |
     +----------------+          +----------------+
```

| Rule ID | Description | Enforcement |
|---------|-------------|-------------|
| COM-001 | 各引擎 MUST 通过 API 服务的内部接口互相调用，禁止引擎直接访问其他引擎的数据库 | K8s NetworkPolicy |
| COM-002 | CI Plugin 与 API 服务的通信 MUST 使用 TLS 1.2+，通过 API Token 认证 | Ingress TLS + JWT Middleware |
| COM-003 | 覆盖率聚合引擎写入 ClickHouse，其他引擎不得直接写入 ClickHouse | K8s NetworkPolicy + RBAC |
| COM-004 | 跨 Namespace 访问（如从 app Namespace 上报覆盖率数据）必须通过 Ingress 域名，不得使用 K8s 内部 DNS 直连 | NetworkPolicy |

### 4.3 Database Access Rules

| Service | Database | Access Level | Connection Method | TF Module |
|---------|----------|--------------|-------------------|-----------| 
| 覆盖率聚合引擎 | ClickHouse | 读写（批量写入） | 原生 TCP Client | `modules/coverage-engine/` |
| 依赖图引擎 | Neo4j | 读写（节点和边创建/更新） | Bolt 协议 | `modules/dep-engine/` |
| 影响分析引擎 | Neo4j | 只读（图遍历查询） | Bolt 协议 | `modules/impact-engine/` |
| 影响分析引擎 | ClickHouse | 只读（覆盖率关联查询） | HTTP Interface | `modules/impact-engine/` |
| 推荐引擎 | ClickHouse | 只读（历史数据查询） | HTTP Interface | `modules/recommend-engine/` |
| Go API 服务 | PostgreSQL | 读写（业务元数据 CRUD） | PgxPool | `modules/api-service/` |
| Go API 服务 | ClickHouse | 只读（覆盖率摘要查询） | HTTP Interface | `modules/api-service/` |

**Rules**:

1. 每个引擎使用独立的 K8s ServiceAccount 访问数据库，禁止共享凭证
2. ClickHouse 写入权限仅授予覆盖率聚合引擎，其他引擎只读
3. Neo4j 写入权限仅授予依赖图引擎，影响分析引擎只读
4. 数据库密码通过 K8s Secret 注入，90 天强制轮换
5. 生产环境禁止任何引擎具有 DDL 权限（CREATE/DROP/ALTER TABLE）

---

## Section 5: Deployment Blocking Rules

### 5.1 Hard Blockers

| Blocker ID | Condition | Detection | Resolution |
|------------|-----------|-----------|------------|
| HB-001 | Neo4j 或 ClickHouse PVC 处于 Pending 状态 | `kubectl get pvc -n precisionqa | grep -v Bound` | 修复 StorageClass 配置，或扩容存储 |
| HB-002 | 生产部署缺少双人审批记录（nishihong + techLead） | CI 流水线审批检查脚本 | 在 Staging Checklist 中补充双人签字 |
| HB-003 | 覆盖率采集引擎写入 ClickHouse 失败率 > 1%（连续 5 分钟） | Prometheus AlertManager | 修复 ClickHouse 连通性或写入超时配置 |
| HB-004 | Neo4j 依赖图查询 P99 > 30 秒（超过 3 倍告警阈值） | Prometheus P99 指标 | 创建缺失索引，启用 Redis 缓存，降级遍历深度 |
| HB-005 | Terraform plan 显示 Neo4j 或 ClickHouse 数据卷被销毁 | `terraform plan` 输出 | 添加 `prevent_destroy = true` lifecycle 块，人工确认 |
| HB-006 | Docker 镜像标签为 `latest`（生产环境禁止） | CI 流水线镜像标签检查 | 改用 `{git-sha}-{version}` 格式标签 |
| HB-007 | K8s NetworkPolicy 允许跨环境 Pod 直连（隔离失效） | 隔离验证脚本 | 修复 namespaceSelector 为精确 Namespace 名称匹配 |

### 5.2 Soft Blockers

| Blocker ID | Condition | Detection | Resolution | Default Action |
|------------|-----------|-----------|------------|----------------|
| SB-001 | Terraform plan 超过 20 个资源变更 | `terraform plan` 摘要 | 人工审查变更列表确认 | Warn + require ack |
| SB-002 | 镜像无漏洞扫描（Trivy）通过记录 | CI 流水线 Trivy 报告 | 执行 Trivy 扫描，修复 CRITICAL 漏洞 | Warn + 阻止推进 |
| SB-003 | 必要 K8s Label 缺失（precisionqa/environment 等） | tfsec 检查 | 添加缺失 Label | Warn + ticket |
| SB-004 | 无 Smoke Test 覆盖新部署的服务 | CI 测试检查 | 添加对应 Smoke Test | Warn |
| SB-005 | ClickHouse coverage_records 表无 TTL 配置 | 检查表 DDL | 添加 `TTL recorded_at + INTERVAL 365 DAY` | Warn |

### 5.3 Environment-Specific Blockers

| Environment | Additional Blockers | Rationale |
|-------------|---------------------|-----------| 
| dev | 无额外阻塞 | dev 环境允许快速迭代，只阻止 PVC Pending 等基础错误 |
| test | 所有 HB + SB-001、SB-002 | test 是集成验证起点，必须有漏洞扫描 |
| staging | 所有 HB + 所有 SB | staging 必须镜像生产质量要求 |
| prod | 所有 HB + 所有 SB + HB-002（双人审批） | 生产最高安全级别，双人确认必须 |

---

## Section 6: Naming & Tagging Dependencies

### 6.1 Resource Naming Dependencies

| Resource Type | Naming Pattern | Depends On | Example |
|---------------|---------------|------------|---------| 
| K8s Namespace | `precisionqa-{env}` | 环境名称 | `precisionqa-prod` |
| K8s Deployment | `precisionqa-{service}-{env}` | Namespace, 服务名 | `precisionqa-api-prod` |
| K8s Service | `precisionqa-{service}-svc-{env}` | Deployment 名称 | `precisionqa-api-svc-prod` |
| K8s Secret | `precisionqa-{db}-credentials-{env}` | 数据库名称, 环境 | `precisionqa-postgres-credentials-prod` |
| ClickHouse Database | `precisionqa_{env}` | 环境名称 | `precisionqa_prod` |
| Neo4j Database | `precisionqa-{env}` | 环境名称 | `precisionqa-prod` |
| Kafka Topic | `precisionqa.{domain}.{event}` | 不区分环境 | `precisionqa.coverage.raw` |
| Grafana Dashboard | `PrecisionQA - {Scope}` | 服务范围 | `PrecisionQA - Platform Health` |

**Rules**:

1. 资源名称不超过 63 字符（K8s Label 限制）
2. 所有名称使用小写字母、数字和连字符，禁止下划线（Kafka Topic 使用点分隔）
3. Terraform resource block 内部名称使用下划线，AWS 资源名使用连字符
4. 禁止硬编码资源名称，全部通过 Terraform 变量派生

### 6.2 Required Tags per Resource Type

| Tag Key | Required On | Format | Example | Enforced By |
|---------|-------------|--------|---------|-------------|
| `app.kubernetes.io/name` | 全部 K8s 资源 | 服务名 | `precisionqa-api` | tfsec |
| `app.kubernetes.io/part-of` | 全部 K8s 资源 | `precisionqa` | `precisionqa` | tfsec |
| `precisionqa/environment` | 全部资源 | `dev/test/staging/prod` | `prod` | tfsec |
| `precisionqa/team` | 全部资源 | 团队名 | `platform-qa-team` | tfsec |
| `precisionqa/cost-center` | 全部资源 | 成本中心代码 | `CC-PQA-001` | tfsec |
| `precisionqa/component` | 引擎和存储资源 | 组件名 | `coverage-engine`, `neo4j` | tfsec |
| `DataClassification` | ClickHouse, PostgreSQL, Neo4j | `internal` | `internal` | checkov |

### 6.3 Tag-Based Access Control Rules

| Rule | Tag Condition | Effect | Scope |
|------|--------------|--------|-------|
| TBA-001 | `precisionqa/environment = prod` AND 调用者非 `precisionqa-admin-role` | 拒绝修改操作 | prod Namespace 所有资源 |
| TBA-002 | `DataClassification = internal` AND 请求来自未认证的调用者 | 拒绝读取（返回 403） | ClickHouse / Neo4j 查询 |
| TBA-003 | `precisionqa/environment` Label 缺失 | 拒绝资源创建 | 全部 K8s 资源 |

---

## Section 7: Validation Checklists

### 7.1 Pre-Deployment Checklist

- [ ] Terraform plan 无错误且已经 nishihong + techLead 双人审查（🔴 生产部署必须）
- [ ] 所有 Hard Blockers（Section 5.1 HB-001~007）已解决或有书面豁免
- [ ] 所有 Soft Blockers（Section 5.2 SB-001~005）已确认
- [ ] Docker 镜像 Trivy 漏洞扫描通过（无 CRITICAL 级漏洞）
- [ ] 目标环境节点内存 ≥ 16GB 可分配（Neo4j + ClickHouse 共存需求）
- [ ] StorageClass 存在且有 Default 或 values.yaml 中显式指定
- [ ] 必要 K8s Secret（数据库凭证、API Token）已提前创建
- [ ] 回滚方案已记录并测试（`helm rollback` 命令验证）
- [ ] 部署在维护窗口内（生产：每周三 22:00-00:00 北京时间）
- [ ] 受影响的种子项目团队已提前通知（影响其 CI 流水线）

### 7.2 Post-Deployment Validation

- [ ] Terraform apply 无错误完成
- [ ] 所有 Pod 状态 Running（`kubectl get pods -n precisionqa`）
- [ ] API 健康检查通过（`curl /api/v1/health` 返回 200）
- [ ] ClickHouse 可写入（执行测试写入 + 查询）
- [ ] Neo4j Bolt 可连接（`cypher-shell "RETURN 1"`）
- [ ] Kafka Topic 消费正常（Producer + Consumer 测试）
- [ ] Prometheus 指标正常暴露（`/api/v1/metrics`）
- [ ] Grafana Dashboard 数据正常显示（无 "No Data" 面板）
- [ ] 覆盖率上报全链路冒烟测试通过（POST /coverage/upload → ClickHouse 查询）
- [ ] 影响分析冒烟测试通过（POST /analysis/impact 返回结果 < 10s）

### 7.3 Environment Readiness Checklist

| Check | dev | test | staging | prod |
|-------|-----|------|---------|------|
| K8s Namespace + NetworkPolicy 就绪 | [ ] | [ ] | [ ] | [ ] |
| RBAC + ServiceAccount 创建 | [ ] | [ ] | [ ] | [ ] |
| PostgreSQL 部署并初始化 Schema | [ ] | [ ] | [ ] | [ ] |
| ClickHouse 部署并创建 coverage_records | [ ] | [ ] | [ ] | [ ] |
| Neo4j 部署并初始化约束索引 | [ ] | [ ] | [ ] | [ ] |
| Redis 部署并配置 LRU | [ ] | [ ] | [ ] | [ ] |
| Kafka 部署并创建 Topic | [ ] | [ ] | [ ] | [ ] |
| 覆盖率聚合引擎就绪 | [ ] | [ ] | [ ] | [ ] |
| 依赖图引擎就绪 | [ ] | [ ] | [ ] | [ ] |
| 影响分析引擎就绪 | [ ] | [ ] | [ ] | [ ] |
| 推荐引擎就绪 | [ ] | [ ] | [ ] | [ ] |
| Go API 服务就绪 | [ ] | [ ] | [ ] | [ ] |
| React Frontend 就绪 | [ ] | [ ] | [ ] | [ ] |
| Ingress + TLS 就绪 | [ ] | [ ] | [ ] | [ ] |
| Prometheus + Grafana 监控就绪 | [ ] | [ ] | [ ] | [ ] |

### 7.4 Rollback Validation

- [ ] 已从备份恢复 Terraform state（如 state 文件损坏）
- [ ] API 服务运行上一版本镜像（`kubectl get pod -o jsonpath='{.spec.containers[0].image}'`）
- [ ] ClickHouse 数据完整性验证（覆盖率记录数未异常减少）
- [ ] Neo4j 依赖图节点数与回滚前一致
- [ ] 告警规则已恢复正常状态
- [ ] 事故 Ticket 已创建，包含根因摘要
- [ ] Post-mortem 会议已安排（24 小时内）

---

## Section 8: Common Patterns

### 8.1 新项目接入 PrecisionQA 模式

**Prerequisites**: 项目有 CI 流水线（Jenkins/GitLab CI），有 Java 或 JS/TS 测试。

**Steps**:

1. **申请 Project ID**: 通过 Web Console 创建项目，获取 `project_id` 和 API Token
2. **接入覆盖率采集**:
   - Java: 在 pom.xml 添加 JaCoCo Maven Plugin，在 CI 注入 JVM 参数 `-javaagent:jacoco-agent.jar=address=...,project_id=${PROJECT_ID}`
   - JS/TS: 安装 `@precisionqa/istanbul-reporter`，在 Jest 配置添加 reporter
3. **触发依赖图初始化**: 在 CI 添加步骤调用 `POST /api/v1/dependency-graph/rebuild` 触发全量依赖图构建（首次）
4. **配置影响分析 Hook**: 在 PR Webhook 中调用 `POST /api/v1/analysis/impact` 传入 git diff
5. **配置质量门禁**: 在 CI 中根据推荐结果设置失败条件（覆盖率下降 > 5% 拒绝合并）
6. **更新依赖矩阵**: 在 Section 4.3 数据库访问表中记录该项目的测试类型和覆盖率需求

### 8.2 分析引擎 Schema 变更模式

**Prerequisites**: Schema 变更脚本已测试，影响评估完成。

**Steps**:

1. **创建可逆变更**: 每个 Schema UP 变更必须有对应的 DOWN 变更（Cypher REMOVE / ClickHouse ALTER / PostgreSQL ALTER）
2. **dev 验证**: 在 dev 环境执行 Schema 变更，验证引擎启动无异常
3. **test 验证**: 执行集成测试套件，验证引擎兼容新 Schema
4. **staging 验证**: 使用生产数据快照验证，监控查询性能无退化
5. **生产执行**: 在维护窗口执行，双人在场确认
6. **验证**: 执行数据完整性检查，监控引擎错误率 30 分钟
7. **完成**: 更新 Section 3.2 依赖矩阵中相关 Schema 说明

### 8.3 Multi-Region Pattern（Phase 3 扩展规划）

**Prerequisites**: 主区域（China-North）完整部署并稳定运行 3 个月+。

**Steps**:

1. **DR 区域基础设施**: 使用相同 Terraform 模块在 DR 区域（如 China-South）部署存储层
2. **ClickHouse 跨区域同步**: 配置 ClickHouse 基于 ZooKeeper 的跨区域副本或 ReplicatedMergeTree
3. **Neo4j 读副本**: 在 DR 区域部署 Neo4j 读副本（Causal Clustering）
4. **DNS Failover**: 配置主备 DNS 解析，主区域故障时自动切换
5. **测试故障切换**: 模拟主区域 Neo4j 宕机，验证自动切换到 DR 副本
6. **记录 RTO/RPO**:
   - RTO 目标: 15 分钟（覆盖率采集中断到恢复）
   - RPO 目标: 5 分钟（ClickHouse 数据最大丢失窗口）
7. **定期演练**: 每季度执行一次故障切换演练

---

## Footer

| Field | Value |
|-------|-------|
| **Version** | 1.0 |
| **Last Updated** | 2026-04-25 |
| **Author** | nishihong |
| **Approved By** | nishihong / techLead |
| **Next Review Date** | 2026-10-25 |

**评审人（至少 2 人，🔴 HARD BLOCKER 条目变更必须双人审批）**:

| 评审人 | 角色 | 关注条目 | 状态 |
|-------|------|---------|------|
| nishihong | 架构负责人 | 全部条目，重点 Section 5 Blocker 规则 | ✅ 已批准 |
| techLead | 技术负责人 | Section 3 依赖矩阵、Section 4 跨服务通信规则 | ✅ 已批准 |
