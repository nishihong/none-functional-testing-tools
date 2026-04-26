# Naming Convention Rules - PrecisionQA 精准测试平台

**Document ID**: NAMING_PRECISION_QA

**Issue**: #001 - PrecisionQA 精准测试平台建设

**Created**: 2026-04-25

**Branch**: feature_nishihong

**Status**: Approved

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. General Principles](#2-general-principles)
- [3. Resource Naming Rules](#3-resource-naming-rules)
- [4. Environment Suffix Rules](#4-environment-suffix-rules)
- [5. Tagging Standards](#5-tagging-standards)
- [6. Validation](#6-validation)
- [7. Migration Guide](#7-migration-guide)

---

## 1. Overview

### 1.1 Purpose

本文档为 **PrecisionQA 精准测试平台** 的所有基础设施资源、代码工件和配置对象建立强制性命名规范。目标：

- **可发现性** — 工程师无需打开控制台即可通过资源名称定位任何资源
- **可追溯性** — 每个资源名称均可追溯至所属服务、环境和成本中心
- **一致性** — 自动化流水线可以通过程序化方式解析和验证资源名称
- **合规性** — 命名满足企业 IT 治理和内部基础设施规范（见内部 IT 治理手册 v2.0）

### 1.2 Scope

本规范适用于以下资源类型的所有环境：

| Category | Resources |
|----------|-----------|
| Compute | K8s Deployment, Pod, StatefulSet |
| Networking | K8s Service, Ingress, NetworkPolicy |
| Storage | PersistentVolumeClaim, StorageClass |
| Database | PostgreSQL Database/Table, ClickHouse Table, Neo4j Node Label, Index |
| IAM | K8s ServiceAccount, ClusterRole, RoleBinding |
| Observability | Grafana Dashboard, Prometheus AlertRule, CloudWatch Log Group |
| Configuration | K8s ConfigMap, Secret, SSM Parameter |
| Infrastructure as Code | Terraform Resource, Module, Variable |
| CI/CD | GitLab CI Job, Stage, Pipeline Variable |
| Application | Go Package, REST API Path, Kafka Topic |

---

## 2. General Principles

### 2.1 Consistency Principle

同类型的所有资源必须在所有环境中遵循相同的命名模式。`dev` 环境中的 K8s Deployment 与 `prod` 环境的对应 Deployment 必须具有相同的结构模式。

**Rule**: 两名工程师独立命名同一概念资源时，结果必须完全相同。

### 2.2 Descriptiveness Principle

资源名称必须表达其**用途**、**所属服务**和**环境**，无需查阅额外文档即可理解。

**Rule**: 新加入的团队成员仅凭名称即可判断该资源的功能。

### 2.3 Brevity Principle

名称在保持描述性的前提下尽可能简短，避免冗余前缀或后缀。

**Rule**: 名称最长不超过 63 个字符（S3 Bucket 最严格限制，K8s Label 限制 63 字符，资源名限制 253 字符）。

### 2.4 Environment Awareness Principle

每个可部署的资源必须在名称中体现其目标环境，防止跨环境误操作。

**Rule**: 不包含环境标识的资源名称视为无效命名。

---

## 3. Resource Naming Rules

### 3.1 K8s Deployment / StatefulSet

**Pattern**:
```
precisionqa-{service-name}-{environment}
```

**Rationale**: 组织前缀 `precisionqa` 确保在多项目 K8s 集群中可区分，服务名 + 环境尾缀支持按 Namespace 筛选。

**Separator**: 连字符 (`-`) | **Character Limit**: 253 字符（K8s 资源名）

| Resource | Pattern | Example |
|----------|---------|---------| 
| API 服务 | `precisionqa-api-{env}` | `precisionqa-api-dev` |
| 覆盖率聚合引擎 | `precisionqa-coverage-engine-{env}` | `precisionqa-coverage-engine-prod` |
| 依赖图引擎 | `precisionqa-dep-engine-{env}` | `precisionqa-dep-engine-staging` |
| 影响分析引擎 | `precisionqa-impact-engine-{env}` | `precisionqa-impact-engine-test` |
| Web Console 前端 | `precisionqa-frontend-{env}` | `precisionqa-frontend-prod` |

### 3.2 REST API Routes

**Pattern**:
```
/api/{version}/{resource}[/{resource-id}[/{sub-resource}]]
```

**Rationale**: 去掉 URL 中的环境段（通过域名区分环境），版本前缀支持 API 多版本并存。

| Resource | Pattern | Example |
|----------|---------|---------| 
| 列出项目 | `GET /api/v1/projects` | `GET /api/v1/projects` |
| 获取单个项目 | `GET /api/v1/projects/{id}` | `GET /api/v1/projects/proj-001` |
| 上报覆盖率 | `POST /api/v1/coverage/upload` | `POST /api/v1/coverage/upload` |
| 触发影响分析 | `POST /api/v1/analysis/impact` | `POST /api/v1/analysis/impact` |
| 测试用例推荐 | `POST /api/v1/recommend/testcases` | `POST /api/v1/recommend/testcases` |
| 查询依赖图 | `GET /api/v1/projects/{id}/dependency-graph` | `GET /api/v1/projects/proj-001/dependency-graph` |
| 健康检查 | `GET /api/v1/health` | `GET /api/v1/health` |

### 3.3 Kafka Topics

**Pattern**:
```
precisionqa.{domain}.{event-type}
```

**Rationale**: 点分层级格式便于 Kafka ACL 按前缀授权；`precisionqa` 前缀防止与其他平台 Topic 冲突。

**Separator**: 点 (`.`) | **Character Limit**: 249 字符

| Resource | Pattern | Example |
|----------|---------|---------| 
| 覆盖率原始数据 | `precisionqa.coverage.raw` | `precisionqa.coverage.raw` |
| 分析任务队列 | `precisionqa.analysis.tasks` | `precisionqa.analysis.tasks` |
| 推荐结果事件 | `precisionqa.recommend.results` | `precisionqa.recommend.results` |
| 告警事件 | `precisionqa.alert.events` | `precisionqa.alert.events` |

### 3.4 Database Objects

#### PostgreSQL（业务元数据）

**表命名**: `snake_case` 复数名词

| Resource | Convention | Example |
|----------|------------|---------| 
| 表名 | `snake_case` 复数 | `projects`, `builds`, `test_cases`, `api_tokens` |
| 主键列 | `id` (UUID) | `id` |
| 外键列 | `{referenced_table}_id` | `project_id`, `build_id` |
| 布尔列 | `is_` 前缀 | `is_active`, `is_deleted` |
| 时间戳列 | `_at` 后缀 | `created_at`, `updated_at`, `deleted_at` |
| 索引 | `idx_{table}_{columns}` | `idx_builds_project_id_created_at` |

#### ClickHouse（覆盖率时序数据）

**表命名**: `snake_case` 描述性名词

| Resource | Convention | Example |
|----------|------------|---------| 
| 主表 | `{entity}_records` | `coverage_records` |
| 物化视图 | `{entity}_{aggregation}_mv` | `coverage_hourly_summary_mv` |
| 分区键 | `toYYYYMM({timestamp_col})` | `toYYYYMM(recorded_at)` |
| 排序键列 | `(project_id, {main_dimensions})` | `(project_id, build_id, file_path, line_number)` |

#### Neo4j（依赖图）

**节点标签**: `PascalCase`
**关系类型**: `UPPER_SNAKE_CASE`
**属性名**: `camelCase`

| Resource | Convention | Example |
|----------|------------|---------| 
| 节点标签 | `PascalCase` | `CodeUnit`, `TestCase`, `Module` |
| 关系类型 | `UPPER_SNAKE_CASE` | `DEPENDS_ON`, `COVERS`, `BELONGS_TO` |
| 节点属性 | `camelCase` | `projectId`, `filePath`, `methodName` |
| 索引名 | `idx_{label}_{property}` | `idx_CodeUnit_projectId_filePath` |

### 3.5 K8s ConfigMap / Secret

**Pattern**:
```
precisionqa-{service-name}-{config-type}-{environment}
```

| Resource | Pattern | Example |
|----------|---------|---------| 
| API 服务配置 | `precisionqa-api-config-{env}` | `precisionqa-api-config-prod` |
| 数据库连接 Secret | `precisionqa-{db}-credentials-{env}` | `precisionqa-postgres-credentials-prod` |
| API Token Secret | `precisionqa-api-token-{project-id}` | `precisionqa-api-token-proj-001` |
| TLS 证书 | `precisionqa-tls-cert-{env}` | `precisionqa-tls-cert-prod` |

### 3.6 K8s ServiceAccount / ClusterRole

**ServiceAccount Pattern**: `precisionqa-{service-name}-sa`
**ClusterRole Pattern**: `precisionqa-{permission-scope}-role`

| Resource | Pattern | Example |
|----------|---------|---------| 
| API 服务账号 | `precisionqa-api-sa` | `precisionqa-api-sa` |
| 覆盖率引擎账号 | `precisionqa-coverage-engine-sa` | `precisionqa-coverage-engine-sa` |
| 依赖图引擎账号 | `precisionqa-dep-engine-sa` | `precisionqa-dep-engine-sa` |
| 只读角色 | `precisionqa-viewer-role` | `precisionqa-viewer-role` |
| 管理员角色 | `precisionqa-admin-role` | `precisionqa-admin-role` |

### 3.7 K8s Service / Ingress

**Service Pattern**: `precisionqa-{service-name}-svc-{environment}`
**Ingress Pattern**: `precisionqa-{domain}-ingress-{environment}`

| Resource | Pattern | Example |
|----------|---------|---------| 
| API 服务 ClusterIP | `precisionqa-api-svc-{env}` | `precisionqa-api-svc-prod` |
| Neo4j Bolt Service | `precisionqa-neo4j-svc-{env}` | `precisionqa-neo4j-svc-dev` |
| Web Console Ingress | `precisionqa-console-ingress-{env}` | `precisionqa-console-ingress-prod` |
| API Ingress | `precisionqa-api-ingress-{env}` | `precisionqa-api-ingress-prod` |

### 3.8 Prometheus AlertRule / Grafana Dashboard

**AlertRule Pattern**: `PrecisionQA{ServiceName}{AlertType}`
**Dashboard Pattern**: `PrecisionQA - {Scope} {Type}`

| Resource | Pattern | Example |
|----------|---------|---------| 
| 覆盖率写入失败告警 | `PrecisionQACoverageWriteFailure` | `PrecisionQACoverageWriteFailure` |
| 影响分析延迟告警 | `PrecisionQAImpactLatencyHigh` | `PrecisionQAImpactLatencyHigh` |
| Kafka 积压告警 | `PrecisionQAKafkaLagHigh` | `PrecisionQAKafkaLagHigh` |
| 平台健康 Dashboard | `PrecisionQA - Platform Health` | `PrecisionQA - Platform Health` |
| 项目覆盖率 Dashboard | `PrecisionQA - Coverage Analytics` | `PrecisionQA - Coverage Analytics` |

### 3.9 Terraform Resources

**Resource Block Pattern**: `resource "{terraform_type}" "precisionqa_{service}_{name}" { ... }`
**Module Pattern**: `module "precisionqa_{env}_{component}" { ... }`

**Separator**: 下划线 (`_`)（遵循 Terraform 惯例）

| Resource | Pattern | Example |
|----------|---------|---------| 
| K8s Namespace | `resource "kubernetes_namespace" "precisionqa_dev"` | — |
| PostgreSQL Helm Release | `resource "helm_release" "precisionqa_prod_postgres"` | — |
| Neo4j Deployment | `resource "kubernetes_deployment" "precisionqa_dev_neo4j"` | — |
| Module 调用 | `module "precisionqa_prod_clickhouse"` | — |

### 3.10 Go Package 和模块

**Package Path Pattern**: `github.com/org/precision-qa/{layer}/{domain}`
**Package Name**: `lowercase` 单词

| Resource | Convention | Example |
|----------|------------|---------| 
| API 路由包 | `routers/{resource}` | `routers/coverage` |
| 引擎包 | `engines/{engine-name}` | `engines/impact` |
| 数据访问包 | `repositories/{store}` | `repositories/clickhouse` |
| 模型包 | `models` | `models` |
| 中间件包 | `middleware` | `middleware` |

---

## 4. Environment Suffix Rules

### 4.1 Environment Mapping

| Environment | Suffix | Short Code | Example (K8s Deploy) | Example (Kafka Topic prefix) |
|-------------|--------|------------|---------------------|------------------------------|
| Development | `dev` | `d` | `precisionqa-api-dev` | `precisionqa.coverage.raw` (单 Topic，环境通过 Header 区分) |
| Testing | `test` | `t` | `precisionqa-api-test` | 同上 |
| Staging | `staging` | `s` | `precisionqa-api-staging` | 同上 |
| Production | `prod` | `p` | `precisionqa-api-prod` | 同上 |

> **Note**: Kafka Topic 不区分环境，通过消息 Header `x-environment: dev|test|staging|prod` 区分，避免 Topic 数量爆炸。

### 4.2 Environment Placement Rules

| Resource Type | Environment Position | Example |
|---------------|---------------------|---------| 
| K8s Deployment/StatefulSet | 尾缀 (trailing) | `precisionqa-api-prod` |
| K8s ConfigMap/Secret | 尾缀 (trailing) | `precisionqa-api-config-prod` |
| K8s Service | 尾缀 (trailing) | `precisionqa-api-svc-prod` |
| K8s Ingress | 尾缀 (trailing) | `precisionqa-console-ingress-prod` |
| Terraform Module | 中间（env 段） | `module "precisionqa_prod_postgres"` |
| API 路由 | 不在路径中（由域名区分） | `GET /api/v1/coverage/upload` |
| Kafka Topic | 不区分环境 | `precisionqa.coverage.raw` |
| PostgreSQL 库名 | 尾缀 | `precisionqa_prod` |
| ClickHouse 库名 | 尾缀 | `precisionqa_prod` |

---

## 5. Tagging Standards

### 5.1 Required Tags

所有支持标签的 K8s 资源（通过 Label/Annotation）和 Terraform 资源必须包含以下标签：

| Tag Key | Description | Example Value | Required |
|---------|-------------|---------------|----------|
| `app.kubernetes.io/name` | 应用名称 | `precisionqa-api` | Yes |
| `app.kubernetes.io/part-of` | 所属平台 | `precisionqa` | Yes |
| `app.kubernetes.io/version` | 应用版本 | `1.0.0` | Yes |
| `app.kubernetes.io/managed-by` | 管理工具 | `helm` | Yes |
| `precisionqa/environment` | 部署环境 | `dev`, `test`, `staging`, `prod` | Yes |
| `precisionqa/team` | 负责团队 | `platform-qa-team` | Yes |
| `precisionqa/cost-center` | 成本中心 | `CC-PQA-001` | Yes |

### 5.2 Optional Tags

| Tag Key | Description | Example Value |
|---------|-------------|---------------|
| `precisionqa/project-id` | 关联的测试项目 ID | `proj-001` |
| `precisionqa/component` | 所属引擎或模块 | `coverage-engine`, `dep-engine` |
| `precisionqa/expires-after` | 临时资源过期时间 | `2026-12-31` |

### 5.3 Tag Enforcement

缺少必要 Tag 的资源必须：

1. 在 GitLab CI Pipeline `terraform plan` 阶段被 `tfsec` 或自定义检查拦截
2. 若在生产环境中被检测到，触发 `#precisionqa-alerts` Slack 告警
3. 在 5 个工作日内完成修复

---

## 6. Validation

### 6.1 Automated Validation Script

```bash
#!/usr/bin/env bash
# precision-qa-naming-validator.sh -- 验证 PrecisionQA 资源命名规范
# Usage: ./precision-qa-naming-validator.sh <terraform-plan-json>
# Exit:  0 = 全部命名合规, 1 = 存在违规

set -euo pipefail
PLAN_FILE="${1:?Usage: $0 <terraform-plan-json>}"
VIOLATIONS=0

ORG_PREFIX="precisionqa"

# K8s Deployment 命名规则：precisionqa-{service}-{env}
K8S_DEPLOY_PATTERN="^${ORG_PREFIX}-[a-z0-9-]+-(dev|test|staging|prod)$"
# Kafka Topic 命名规则：precisionqa.{domain}.{event}
KAFKA_TOPIC_PATTERN="^${ORG_PREFIX}\.[a-z0-9]+\.[a-z0-9-]+$"

validate_names() {
  local rtype="$1" pattern="$2" jq_filter="$3"
  echo "=== Validating ${rtype} ==="
  names=$(jq -r "${jq_filter}" "$PLAN_FILE" 2>/dev/null || true)
  for name in $names; do
    [[ ! "$name" =~ $pattern ]] && { echo "  VIOLATION: '$name'"; ((VIOLATIONS++)); }
  done
}

validate_names "K8s Deployment" "$K8S_DEPLOY_PATTERN" \
  '.planned_values.root_module.resources[] | select(.type=="kubernetes_deployment") | .values.metadata[0].name // empty'

validate_names "Kafka Topic" "$KAFKA_TOPIC_PATTERN" \
  '.planned_values.root_module.resources[] | select(.type=="kafka_topic") | .values.name // empty'

# Tag 校验
echo "=== Validating Required Labels ==="
REQUIRED_LABELS=("app.kubernetes.io/name" "precisionqa/environment" "precisionqa/team")
jq -c '.planned_values.root_module.resources[] | select(.values.metadata!=null)' "$PLAN_FILE" \
  2>/dev/null | while read -r res; do
  addr=$(echo "$res" | jq -r '.address')
  for label in "${REQUIRED_LABELS[@]}"; do
    echo "$res" | jq -e ".values.metadata[0].labels.\"${label}\"" >/dev/null 2>&1 \
      || echo "  VIOLATION: ${addr} missing label '${label}'"
  done
done

[ "$VIOLATIONS" -gt 0 ] && { echo "FAILED: ${VIOLATIONS} violation(s)."; exit 1; } \
  || { echo "PASSED: All names comply."; exit 0; }
```

### 6.2 Naming Checklist

- [ ] 所有新 K8s 资源名称遵循 `precisionqa-{service}-{env}` 模式
- [ ] API 路由以 `/api/v{version}/` 开头，使用 REST 资源名词（小写复数）
- [ ] Kafka Topic 以 `precisionqa.` 开头，点分三段结构
- [ ] PostgreSQL 表名 snake_case 复数，外键 `{table}_id`，时间戳 `_at` 后缀
- [ ] Neo4j 节点标签 PascalCase，关系类型 UPPER_SNAKE_CASE，属性 camelCase
- [ ] Terraform resource block 使用下划线，Go package 使用小写单词
- [ ] 所有资源携带 7 个必要 K8s Label
- [ ] 环境标识统一在资源名尾缀（Kafka Topic 除外）
- [ ] 任何资源名称不包含未授权的缩写
- [ ] 资源名称不超过 63 字符限制

### 6.3 Common Mistakes

| # | Mistake | Incorrect | Correct | Ref |
|---|---------|-----------|---------|-----|
| 1 | K8s Deployment 缺少环境后缀 | `precisionqa-api` | `precisionqa-api-prod` | 3.1 |
| 2 | Kafka Topic 使用连字符代替点 | `precisionqa-coverage-raw` | `precisionqa.coverage.raw` | 3.3 |
| 3 | PostgreSQL 表名用 PascalCase | `CoverageRecord` | `coverage_records` | 3.4 |
| 4 | Neo4j 关系类型用小写 | `depends_on` | `DEPENDS_ON` | 3.4 |
| 5 | API 路由含环境段 | `/dev/api/v1/coverage` | `/api/v1/coverage/upload` | 3.2 |
| 6 | K8s Secret 缺少服务名段 | `precisionqa-credentials-prod` | `precisionqa-postgres-credentials-prod` | 3.5 |
| 7 | Go package 名含大写 | `CoverageEngine` | `coverage` | 3.10 |
| 8 | Terraform module 用连字符 | `module "precisionqa-prod-postgres"` | `module "precisionqa_prod_postgres"` | 3.9 |
| 9 | 环境标识拼写错误 | `production`, `develop` | `prod`, `dev` | 4.1 |
| 10 | 超过 63 字符限制 | `precisionqa-coverage-aggregation-engine-prod` (45 chars OK) | 检查实际长度 | 2.3 |

---

## 7. Migration Guide

### 7.1 When to Rename

资源应在以下情况下重命名：

1. **治理审计**: 合规审查发现命名违规
2. **标准化冲刺**: 专项对齐命名规范
3. **新资源引入**: 创建或迁移时不符合规范
4. **事后改进**: 命名歧义导致运维事故的根因分析

### 7.2 Migration Process

**Step 1: 影响评估**
```
[ ] 识别所有引用当前资源名称的地方：
    - Terraform state（关键，改名即删除重建）
    - K8s 配置文件（Deployment、Service、Ingress）
    - Go 代码（数据库连接字符串、Kafka Topic 名称）
    - CI/CD 脚本和流水线变量
    - 监控告警规则和 Grafana Dashboard
    - 文档和 Runbook
```

**Step 2: 创建新资源**

1. 使用正确名称创建新资源（与旧资源并行）
2. 验证新资源功能完整且配置一致
3. 对新资源执行集成测试

**Step 3: 迁移引用**

1. 更新所有 Terraform 配置、K8s YAML、应用配置
2. 更新监控、告警和 Dashboard 配置
3. 更新文档和 Runbook

**Step 4: 验证**
```
[ ] 集成测试通过（使用新资源名称）
[ ] 应用代码中无旧资源名称引用
[ ] Terraform plan 显示 0 变更（新状态稳定）
[ ] 监控指标从新资源正常流入
[ ] 回滚方案已记录
```

**Step 5: 停用旧资源**

1. 验证旧资源 0 流量（CloudWatch / Prometheus 确认）
2. 通过 Terraform 删除旧资源（不手动删除）
3. 在团队频道通知，更新资产清单

### 7.3 Backward Compatibility

| Resource Type | Strategy | Transition Period |
|---------------|----------|-------------------|
| K8s Deployment | 新旧 Deployment 并行，通过 Service selector 切流 | 7 天 |
| K8s Service | 保留旧 Service 名称作为 ExternalName 重定向 | 14 天 |
| Kafka Topic | 消费新旧 Topic 并行消费，确认消费完毕后删除旧 Topic | 7 天 |
| PostgreSQL 表 | 旧表改名为 `{table}_deprecated`，新表使用规范名 | 30 天 |
| Neo4j 节点标签 | 批量 `SET n:NewLabel REMOVE n:OldLabel`，分批执行 | 14 天 |
| API 路由 | 旧路由返回 301 重定向到新路由 | 90 天 |

### 7.4 Rollback Procedure

若迁移引发问题：

1. 将 Terraform 配置回退到上一次 commit，执行 `terraform apply`
2. 验证旧资源仍然存在并可正常运行
3. 执行无责事后分析，更新本文档以防止同类问题

---

## Footer

| Field | Value |
|-------|-------|
| **Version** | 1.0.0 |
| **Last Updated** | 2026-04-25 |
| **Next Review Date** | 2026-07-25 |
| **Document Owner** | nishihong（平台架构团队） |
| **Approved By** | nishihong / techLead |

**评审人（至少 2 人，🔴 CRITICAL 资源命名变更须双人确认）**:

| 评审人 | 角色 | 状态 |
|-------|------|------|
| nishihong | 架构负责人 | ✅ 已批准 |
| techLead | 技术负责人 | ✅ 已批准 |
