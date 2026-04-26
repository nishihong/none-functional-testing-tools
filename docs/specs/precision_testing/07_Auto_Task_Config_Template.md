# Auto Task Configuration - PrecisionQA 精准测试平台

**Document ID**: AUTOCONFIG_PRECISION_QA

**Issue**: #001 - PrecisionQA 精准测试平台建设

**Created**: 2026-04-25

**Branch**: feature_nishihong

**Status**: Approved

---

## Table of Contents

- [Section 1: Overview](#section-1-overview)
- [Section 2: Configuration Template](#section-2-configuration-template)
- [Section 3: Configuration Fields Reference](#section-3-configuration-fields-reference)
- [Section 4: Usage Examples](#section-4-usage-examples)
- [Section 5: Integration with Task List](#section-5-integration-with-task-list)
- [Section 6: Customization Guide](#section-6-customization-guide)
- [Section 7: Troubleshooting](#section-7-troubleshooting)

---

## Section 1: Overview

### 1.1 What is AUTO_TASK_CONFIG?

AUTO_TASK_CONFIG 是一个 YAML 配置文件，驱动 PrecisionQA 精准测试平台的自动化任务执行。它定义任务执行方式、分支和提交管理、状态追踪以及验证门禁规则，配合 Task List 文档（`04_Task_List_Template.md`）实现完整的自动化覆盖。

### 1.2 When to Use This Template

- PrecisionQA Phase 1 MVP 基础设施多阶段部署（存储层 → 引擎层 → API → CI 集成）
- 跨环境升级（dev → test → staging → prod）的验证门禁管理
- 分析引擎（依赖图、影响分析、推荐引擎）的批量更新任务
- 需要保证任务执行一致性和可审计性的场景

### 1.3 Integration with Task List Documents

```
[AUTO_TASK_CONFIG.yaml] ----references---->  [04_Task_List_Template.md]
        |                                             |
        | drives execution                            | defines tasks
        v                                             v
   [Automation Engine] ----updates--------> [Task Status 更新]
```

---

## Section 2: Configuration Template

将以下 YAML 复制到 `precision-qa/AUTO_TASK_CONFIG.yaml`：

```yaml
# ==============================================================================
# AUTO_TASK_CONFIG - PrecisionQA 精准测试平台
# Phase 1 MVP 多环境部署自动化配置
# ==============================================================================

execution:
  mode: semi-auto
  max_parallel_tasks: 2
  stop_on_failure: true
  auto_commit: true
  commit_message_prefix: "[precision-qa]"

branch:
  name: "feature_nishihong"
  create_if_missing: false
  base_branch: "main"

commit:
  auto_stage: true
  conventional_commits: true
  message_template: "[type]([scope]): [description]"

status_tracking:
  file: "docs/specs/precision_testing/04_Task_List_Template.md"
  format: "emoji"
  update_frequency: "after_each_task"

progress_documentation:
  enabled: true
  file: "docs/specs/precision_testing/progress/PROGRESS_PRECISION_QA.md"
  include_timestamps: true

blocking_conditions:
  - condition: "Uncommitted changes in working directory"
    action: "stop"
  - condition: "Target environment unreachable"
    action: "stop"
  - condition: "Validation gate failure"
    action: "ask"
  - condition: "Branch divergence from base"
    action: "ask"
  - condition: "Neo4j PVC in Pending state"
    action: "stop"
  - condition: "ClickHouse write latency P99 > 30s"
    action: "ask"
  - condition: "Production deployment without dual approval"
    action: "stop"

environments:
  order: ["dev", "test", "staging", "prod"]
  deploy_sequence: true
  require_approval: ["staging", "prod"]

validation:
  pre_task:
    - "terraform fmt -check -recursive"
    - "terraform validate"
    - "kubectl cluster-info --request-timeout=5s"
  post_task:
    - "terraform plan -detailed-exitcode"
  pre_phase:
    - "bash precision-qa/scripts/pre-deploy-checklist.sh $ENV"
  post_phase:
    - "bash precision-qa/scripts/validate-phase.sh $ENV $PHASE"
```

---

## Section 3: Configuration Fields Reference

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `execution.mode` | string | Yes | `auto` | `semi-auto`：在 staging/prod 环境部署前暂停等待确认 |
| `execution.max_parallel_tasks` | integer | Yes | `3` | PrecisionQA 存储层任务可并行（PostgreSQL/Neo4j/Redis 无依赖），设为 2 |
| `execution.stop_on_failure` | boolean | Yes | `true` | 任一任务失败立即停止，避免在不稳定状态上继续部署 |
| `execution.auto_commit` | boolean | No | `true` | 每个 Terraform/配置变更任务后自动提交 |
| `execution.commit_message_prefix` | string | No | `"[automate]"` | PrecisionQA 专属前缀，方便 git log 筛选 |
| `branch.name` | string | Yes | - | 与 git 实际分支一致：`feature_nishihong` |
| `branch.create_if_missing` | boolean | No | `true` | 已有分支，设为 false |
| `branch.base_branch` | string | Yes | `"main"` | PR 目标分支 |
| `commit.auto_stage` | boolean | No | `true` | 自动 stage 变更文件 |
| `commit.conventional_commits` | boolean | No | `true` | 强制 Conventional Commits 格式 |
| `commit.message_template` | string | No | `"[type]([scope]): [description]"` | `[type]` = feat/fix/chore/docs，`[scope]` = engine/api/infra/ci |
| `status_tracking.file` | string | Yes | - | 指向 PrecisionQA Task List 文档 |
| `status_tracking.format` | string | No | `"emoji"` | emoji 格式（`- [ ]` / `- [x]`）更新 Task 状态 |
| `status_tracking.update_frequency` | string | No | `"after_each_task"` | 每个 Task 完成后立即更新状态 |
| `progress_documentation.enabled` | boolean | No | `true` | 启用进度日志 |
| `progress_documentation.file` | string | No | `"progress.md"` | 单独的进度日志文件路径 |
| `progress_documentation.include_timestamps` | boolean | No | `true` | 记录每个 Task 的开始和完成时间戳 |
| `blocking_conditions[].condition` | string | Yes | - | 阻塞条件描述 |
| `blocking_conditions[].action` | string | Yes | `"stop"` | `stop` = 立即停止；`ask` = 询问是否继续 |
| `environments.order` | string[] | No | `[...]` | 严格按 dev → test → staging → prod 顺序 |
| `environments.deploy_sequence` | boolean | No | `true` | dev 成功后才能到 test，以此类推 |
| `environments.require_approval` | string[] | No | `[...]` | staging 和 prod 需要人工确认（生产必须双人审批）|
| `validation.pre_task` | string[] | No | `[]` | 每个 Task 前执行 terraform fmt 检查和 K8s 连通性验证 |
| `validation.post_task` | string[] | No | `[]` | 每个 Task 后执行 terraform plan 验证状态 |
| `validation.pre_phase` | string[] | No | `[]` | 每个 Phase 前执行 Pre-Deployment Checklist |
| `validation.post_phase` | string[] | No | `[]` | 每个 Phase 后执行全量验证脚本 |

---

## Section 4: Usage Examples

### 4.1 Basic Example - Phase 1 存储层部署（Dev 单环境）

```yaml
# AUTO_TASK_CONFIG - PrecisionQA 存储层 Dev 部署
# 适用场景：首次在 dev 环境部署 PostgreSQL / ClickHouse / Neo4j

execution:
  mode: auto
  max_parallel_tasks: 2
  stop_on_failure: true
  auto_commit: true
  commit_message_prefix: "[pqa-storage]"

branch:
  name: "feature_nishihong"
  create_if_missing: false
  base_branch: "main"

commit:
  auto_stage: true
  conventional_commits: true
  message_template: "feat(infra): [description] - refs #[task_id]"

status_tracking:
  file: "docs/specs/precision_testing/04_Task_List_Template.md"
  format: "emoji"
  update_frequency: "after_each_task"

progress_documentation:
  enabled: true
  file: "docs/specs/precision_testing/progress/PROGRESS_PHASE1_STORAGE.md"
  include_timestamps: true

blocking_conditions:
  - condition: "Uncommitted changes in working directory"
    action: "stop"
  - condition: "Neo4j PVC in Pending state"
    action: "stop"
  - condition: "Node memory < 4Gi allocatable"
    action: "stop"

environments:
  order: ["dev"]
  deploy_sequence: false
  require_approval: []

validation:
  pre_task:
    - "kubectl cluster-info --request-timeout=5s"
    - "kubectl get namespace precisionqa"
  post_task:
    - "terraform plan -detailed-exitcode"
  pre_phase:
    - "bash precision-qa/scripts/pre-deploy-checklist.sh dev"
  post_phase:
    - "bash precision-qa/scripts/validate-storage-layer.sh dev"
```

### 4.2 Advanced Example - 全环境多阶段部署（含生产审批）

```yaml
# AUTO_TASK_CONFIG - PrecisionQA Phase 1 全环境部署
# 适用场景：从 dev 到 prod 的完整环境推进，含 staging/prod 人工审批门禁

execution:
  mode: semi-auto
  max_parallel_tasks: 2
  stop_on_failure: true
  auto_commit: true
  commit_message_prefix: "[precision-qa-deploy]"

branch:
  name: "feature_nishihong"
  create_if_missing: false
  base_branch: "main"

commit:
  auto_stage: true
  conventional_commits: true
  message_template: "[type]([scope]): [description]"

status_tracking:
  file: "docs/specs/precision_testing/04_Task_List_Template.md"
  format: "emoji"
  update_frequency: "after_each_phase"

progress_documentation:
  enabled: true
  file: "docs/specs/precision_testing/progress/PROGRESS_FULL_DEPLOY.md"
  include_timestamps: true

blocking_conditions:
  - condition: "Uncommitted changes in working directory"
    action: "stop"
  - condition: "Target environment unreachable"
    action: "stop"
  - condition: "Validation gate failure"
    action: "ask"
  - condition: "Production deployment without dual approval"
    action: "stop"
  - condition: "Neo4j PVC in Pending state"
    action: "stop"
  - condition: "ClickHouse write latency P99 > 30s"
    action: "ask"
  - condition: "Coverage data collection success rate < 99%"
    action: "ask"

environments:
  order: ["dev", "test", "staging", "prod"]
  deploy_sequence: true
  require_approval: ["staging", "prod"]

validation:
  pre_task:
    - "terraform fmt -check -recursive"
    - "terraform validate"
    - "kubectl cluster-info --request-timeout=5s"
  post_task:
    - "terraform plan -detailed-exitcode"
    - "kubectl get pods -n precisionqa | grep -v Running | grep -v Completed | grep -v NAME && exit 1 || true"
  pre_phase:
    - "bash precision-qa/scripts/pre-deploy-checklist.sh $ENV"
  post_phase:
    - "bash precision-qa/scripts/validate-phase.sh $ENV $PHASE"
    - "curl -sf https://api.precisionqa.$ENV.internal/api/v1/health || exit 1"
```

### 4.3 Minimal Example - 单引擎 Hotfix

```yaml
# AUTO_TASK_CONFIG - 影响分析引擎 Hotfix 部署
# 适用场景：紧急修复影响分析引擎性能问题，直接从 dev 推到 staging（跳过 test）

execution:
  mode: auto
  max_parallel_tasks: 1
  stop_on_failure: true

branch:
  name: "hotfix/impact-engine-timeout"
  create_if_missing: true
  base_branch: "main"

status_tracking:
  file: "docs/specs/precision_testing/04_Task_List_Template.md"
  format: "text"
  update_frequency: "after_each_task"

environments:
  order: ["dev", "staging", "prod"]
  deploy_sequence: true
  require_approval: ["staging", "prod"]

validation:
  post_phase:
    - "curl -sf -X POST https://api.precisionqa.$ENV.internal/api/v1/analysis/impact -d '{\"project_id\":\"smoke-test\",\"git_diff\":\"diff --git a/test.java\"}' || exit 1"
```

---

## Section 5: Integration with Task List

### 5.1 Reference Mechanism

`status_tracking.file` 字段指向 `04_Task_List_Template.md`。自动化引擎读取 Task 的 `**Status**` 字段，在任务完成后从 `PENDING` 更新为 `COMPLETED`，Phase 失败时标记 `BLOCKED`。

### 5.2 Status Update Flow

```
                     AUTO_TASK_CONFIG.yaml
                            |
                 [读取配置和环境变量]
                            |
                            v
   +--------------------------------------------------+
   |              AUTOMATION ENGINE                    |
   |  1. 读取 04_Task_List_Template.md                 |
   |     v                                             |
   |  2. 解析 Phase 和 Task 列表                       |
   |     v                                             |
   |  3. 每个 Task 执行循环:                           |
   |     +-> 执行 pre_task 验证（terraform validate）   |
   |     +-> 执行 Task（terraform apply / kubectl apply）|
   |     +-> 执行 post_task 验证（terraform plan）       |
   |     +-> 更新 Task Status: PENDING -> COMPLETED      |
   |     +-> 写入进度日志（含时间戳）                   |
   |     +-> 自动 commit（if auto_commit=true）           |
   |     v                                             |
   |  4. Phase 完成时:                                 |
   |     +-> 执行 post_phase 验证脚本                  |
   |     +-> staging/prod: 暂停等待人工审批             |
   +--------------------------------------------------+
                   |                  |
                   v                  v
        [Task List 状态更新]  [进度日志追加]
```

### 5.3 Progress Tracking Example

Task List 任务执行前：

```markdown
### Task 1.1: PostgreSQL 部署与业务 Schema 初始化
**Status**: PENDING
```

Task 1.1 完成后自动更新：

```markdown
### Task 1.1: PostgreSQL 部署与业务 Schema 初始化
**Status**: COMPLETED
```

进度日志条目（`PROGRESS_PRECISION_QA.md`）：

```
## 2026-04-25T09:32:14Z - Task 1.1 PostgreSQL 部署与业务 Schema 初始化
- Status: COMPLETED
- Duration: 8m32s
- Validation: pre_task passed (terraform validate OK), post_task passed (plan: 0 changes)
- Commit: feat(infra): deploy postgresql with business schema and row-level security - refs T-101
```

---

## Section 6: Customization Guide

### 6.1 Adding Custom Blocking Conditions

```yaml
blocking_conditions:
  # PrecisionQA 专属阻塞条件

  - condition: "Neo4j PVC in Pending state"
    action: "stop"
    # 存储层 PVC 未就绪时，引擎层部署必须停止

  - condition: "Kafka consumer lag > 100000"
    action: "ask"
    # 消费积压过高时询问是否继续，可能影响引擎稳定性

  - condition: "Coverage data collection success rate < 99%"
    action: "ask"
    # 覆盖率采集成功率低于阈值，推进到下一环境前需要人工确认

  - condition: "Production deployment without dual approval"
    action: "stop"
    # 生产部署必须有 nishihong + techLead 双人审批记录
```

### 6.2 Custom Validation Commands

自动化引擎提供以下环境变量：`$ENV`（当前环境）、`$PHASE`（当前阶段）、`$TASK_ID`（当前任务 ID）。

```yaml
validation:
  pre_task:
    # 基础设施验证
    - "terraform fmt -check -recursive"
    - "tflint --config=.tflint.hcl"
    - "kubectl cluster-info --request-timeout=5s"
  post_task:
    # 部署后验证
    - "curl -sf https://api.precisionqa.$ENV.internal/api/v1/health || exit 1"
    - "kubectl get pods -n precisionqa | grep -E 'CrashLoop|OOMKill|Error' && exit 1 || true"
  pre_phase:
    # Phase 级别环境准备验证（执行 Pre-Deployment Checklist）
    - "bash precision-qa/scripts/pre-deploy-checklist.sh $ENV"
    - "kubectl get storageclass | grep '(default)' || exit 1"
  post_phase:
    # Phase 级别集成验证
    - "bash precision-qa/scripts/validate-phase.sh $ENV $PHASE"
    - "pytest precision-qa/tests/smoke/ -m $ENV --tb=short -q"
```

### 6.3 Environment-Specific Overrides

```yaml
execution:
  mode: semi-auto
  stop_on_failure: true

environments:
  order: ["dev", "test", "staging", "prod"]
  deploy_sequence: true
  require_approval: ["staging", "prod"]

  overrides:
    dev:
      execution:
        mode: auto       # dev 环境全自动，无需人工干预
      validation:
        post_task:
          - "curl -sf http://precisionqa-api-svc-dev.precisionqa.svc.cluster.local/api/v1/health"
    test:
      execution:
        mode: auto
      validation:
        post_phase:
          - "pytest precision-qa/tests/integration/ -m test --tb=short -q"
    staging:
      execution:
        mode: semi-auto  # staging 需要人工确认
      validation:
        post_task:
          - "curl -sf https://api.precisionqa.staging.internal/api/v1/health"
        post_phase:
          - "pytest precision-qa/tests/e2e/ -m staging --tb=short -q"
          - "bash precision-qa/scripts/validate-seed-projects.sh staging"
    prod:
      execution:
        mode: semi-auto
        max_parallel_tasks: 1  # 生产严格串行
      validation:
        post_task:
          - "curl -sf https://api.precisionqa.internal/api/v1/health"
        post_phase:
          - "bash precision-qa/scripts/smoke-test-prod.sh"
          - "bash precision-qa/scripts/verify-ha-config.sh"
          # 🔴 生产部署 post_phase 必须验证双人审批记录
          - "bash precision-qa/scripts/verify-dual-approval.sh $TASK_ID"
```

---

## Section 7: Troubleshooting

### 7.1 Common Issues

| Issue | Cause | Solution |
|-------|-------|---------|
| 任务不执行 | `execution.mode` 设为 `manual` | 改为 `auto` 或 `semi-auto` |
| 状态不更新 | `status_tracking.file` 路径错误 | 验证路径相对于项目根目录且文件存在 |
| Commit 未创建 | `auto_commit` 或 `auto_stage` 为 `false` | 两者均设为 `true` |
| 环境推进被阻塞 | `blocking_conditions` 检测到问题 | 查看进度日志了解具体阻塞条件 |
| staging 验证失败 | 种子项目覆盖率采集成功率低于 99% | 检查 JaCoCo Agent 配置和网络连通性 |
| 生产部署被阻止 | `Production deployment without dual approval` | 在 staging Checklist 中记录 nishihong + techLead 审批 |
| 并行任务冲突 | Neo4j 和 ClickHouse 初始化并行写入冲突 | 降低 `max_parallel_tasks` 至 1 |
| pre_phase 脚本失败 | `pre-deploy-checklist.sh` 中某项检查不通过 | 按 Checklist 0.1-0.5 逐项排查 |

### 7.2 Debug Mode

```yaml
debug:
  enabled: true
  log_file: "debug/autoconfig-debug.log"
  verbosity: "detailed"
  include_environment_variables: false   # 警告：true 会在日志中暴露 Secret，仅本地调试使用
  dry_run: false                         # true 时仅打印将执行的操作，不实际执行（配置验证用）
```

---

**Version**: 1.0
**Last Updated**: 2026-04-25

**评审人（至少 2 人）**:

| 评审人 | 角色 | 状态 |
|-------|------|------|
| nishihong | 架构负责人 | ✅ 已批准 |
| techLead | 技术负责人 | ✅ 已批准 |
