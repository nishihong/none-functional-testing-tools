# Feature Implementation Plan - PrecisionQA 精准测试平台

**Document ID**: FIP_PRECISION_QA

**Issue**: #001 - PrecisionQA 精准测试平台建设

**Created**: 2026-04-25

**Branch**: feature_nishihong

**Status**: Draft

**Author**: nishihong

**Reviewers**: nishihong, techLead

---

## Executive Summary

### Overview

PrecisionQA 精准测试平台基于代码分析和机器学习，实现测试活动的精准化、可量化和可追溯化。本 FIP 覆盖 Phase 1（MVP）的完整技术设计，包括代码插桩引擎、依赖图构建引擎、变更影响分析引擎、规则引擎驱动的用例推荐、覆盖率聚合引擎、REST API 服务、Web Console 和 CI/CD Plugin。实现目标：回归测试执行量降低 60-90%，CI 反馈周期从小时级缩短到分钟级，交付周期 12 周。

### Key Technical Decisions

| Decision | Options Considered | Selected | Rationale |
|----------|-------------------|----------|-----------| 
| 覆盖率存储 | ClickHouse vs TimescaleDB vs InfluxDB | ClickHouse | 列存储聚合性能最优，SQL 生态友好，百亿行时序查询秒级 |
| 依赖图数据库 | Neo4j vs Amazon Neptune vs JanusGraph | Neo4j | Cypher 查询语言成熟，社区版可私有化，图遍历算法丰富 |
| 覆盖率采集-Java | JaCoCo vs Cobertura vs Clover | JaCoCo | Apache 2.0 开源，JVM Agent on-the-fly 模式零侵入，企业广泛验证 |
| 推荐引擎-Phase1 | 规则引擎 vs ML 模型 | 规则引擎 | Phase 1 无历史数据，规则引擎召回率 100%，ML 排入 Phase 2 |
| API 服务语言 | Go vs Java vs Python | Go | 高并发性能，低内存占用，容器化友好，编译为静态二进制 |

### Risk Assessment Summary

| Risk | Severity | Mitigation | Status |
|------|----------|------------|--------|
| ML 模型冷启动，Phase 1 无历史数据 | 🔴 CRITICAL | Phase 1 规则引擎兜底，Phase 2 再启用 ML | Open |
| Neo4j 大型项目依赖图查询超时 | 🟡 HIGH | Redis 缓存依赖计算结果，Neo4j 索引优化 | Open |
| 多语言插桩 Phase 2 延期风险 | 🟡 HIGH | Phase 1 仅保证 Java + JS/TS，其余语言排期灵活 | Open |
| CI Plugin 各平台接入阻力 | 🟢 MEDIUM | 先内部 3 个种子项目验证，再推广 | Open |
| ClickHouse 大批量写入背压 | 🟢 MEDIUM | Kafka 异步缓冲，批量写入优化 | Open |

---

## Section 1: Architecture Design

### 1.1 System Architecture

```mermaid
graph TB
    subgraph "接入层"
        WEB[Web Console<br/>React + TypeScript]
        API_GW[REST API<br/>Go HTTP Server]
        CI_PLUGIN[CI Plugin<br/>Jenkins/GitLab/GHA]
        IDE[IDE Plugin<br/>VS Code Extension]
    end

    subgraph "平台服务层"
        ORCH[任务调度器<br/>Go goroutine pool]
        AUTH[认证鉴权服务<br/>JWT + RBAC]
        NOTIFY[通知告警服务<br/>Slack/Webhook]
    end

    subgraph "分析引擎层"
        INSTR[代码插桩引擎<br/>JaCoCo / Istanbul]
        DEP[依赖图构建引擎<br/>AST 解析 + 运行时]
        IMPACT[影响分析引擎<br/>图遍历 + 风险评分]
        RECO[智能推荐引擎<br/>规则引擎 + XGBoost]
        COV[覆盖率聚合引擎<br/>Merge + 多维度计算]
    end

    subgraph "采集层"
        JACOCO[JaCoCo Agent<br/>Java on-the-fly]
        ISTANBUL[Istanbul/V8<br/>JS/TS Coverage]
        RUNNER[测试执行器<br/>各框架上报]
    end

    subgraph "数据存储层"
        PG[(PostgreSQL<br/>业务元数据)]
        NEO[(Neo4j<br/>代码依赖图)]
        CK[(ClickHouse<br/>覆盖率时序)]
        REDIS[(Redis<br/>缓存)]
        KAFKA[Kafka<br/>异步消息队列]
    end

    接入层 --> 平台服务层
    平台服务层 --> 分析引擎层
    采集层 --> KAFKA
    KAFKA --> 分析引擎层
    分析引擎层 --> PG
    分析引擎层 --> NEO
    分析引擎层 --> CK
    分析引擎层 --> REDIS

    style WEB fill:#e1f5ff
    style API_GW fill:#e1f5ff
    style NEO fill:#fce4ec
    style CK fill:#fce4ec
    style KAFKA fill:#fff4e1
```

### 1.2 Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PrecisionQA 核心服务                       │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │ Coverage API │  │ Analysis API │  │ Recommend API│       │
│  │ /coverage/*  │  │ /impact/*    │  │ /recommend/* │       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘       │
│         │                 │                 │                │
│         └────────┬────────┘─────────────────┘                │
│                  │                                           │
│                  ▼                                           │
│         ┌────────────────┐                                   │
│         │  核心服务总线   │                                   │
│         │  (Go Router)   │                                   │
│         └───────┬────────┘                                   │
│                 │                                             │
│         ┌───────┴────────┐                                   │
│         │                │                                   │
│         ▼                ▼                                   │
│  ┌──────────────┐  ┌──────────────┐                         │
│  │ 引擎层调用器  │  │ 数据访问层   │                         │
│  │ Engine Caller│  │ DAO / Repo   │                         │
│  └──────────────┘  └──────────────┘                         │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 Data Flow

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant CI as CI 流水线
    participant Plugin as PrecisionQA Plugin
    participant API as API 服务
    participant Impact as 影响分析引擎
    participant Neo4j as Neo4j 依赖图
    participant Reco as 推荐引擎
    participant CK as ClickHouse

    Note over Dev,CK: PR 提交 → 精准测试推荐完整链路

    Dev->>CI: 1. git push，PR 创建
    CI->>Plugin: 2. 触发 PrecisionQA Plugin
    Plugin->>API: 3. POST /api/v1/analysis/impact { git_diff, project_id }
    API->>Impact: 4. 解析 git diff，提取变更方法列表

    alt 依赖图已就绪
        Impact->>Neo4j: 5a. MATCH (n) WHERE n.method IN changes MATCH (n)-[:DEPENDS_ON*..3]->(m)
        Neo4j-->>Impact: 6a. 返回受影响模块和方法列表
    else 依赖图过期
        Impact->>API: 5b. 触发增量依赖图重建任务
        API-->>Impact: 6b. 重建完成后继续
    end

    Impact->>Reco: 7. 传入影响模块列表，请求推荐
    Reco->>CK: 8. 查询历史覆盖映射：SELECT test_id FROM coverage WHERE covered_unit IN impacts
    CK-->>Reco: 9. 返回覆盖变更代码的测试用例集合
    Reco-->>API: 10. 推荐结果 {test_cases[], confidence, reduction_rate}
    API-->>Plugin: 11. 返回精准测试执行计划
    Plugin-->>CI: 12. 执行精选用例集，返回结果
```

### 1.4 API Design

| Method | Path | Description | Auth | Idempotent |
|--------|------|-------------|------|------------|
| GET | `/api/v1/projects` | 列出项目列表 | JWT | Yes |
| POST | `/api/v1/projects` | 创建项目 | JWT | No |
| GET | `/api/v1/projects/{id}/coverage` | 查询项目覆盖率 | JWT/Token | Yes |
| POST | `/api/v1/coverage/upload` | 上报覆盖率数据（Agent 调用） | API Token | No |
| POST | `/api/v1/analysis/impact` | 变更影响分析 | API Token | No |
| GET | `/api/v1/analysis/impact/{id}` | 查询影响分析结果 | JWT/Token | Yes |
| POST | `/api/v1/recommend/testcases` | 请求测试用例推荐 | API Token | No |
| GET | `/api/v1/recommend/{id}` | 查询推荐结果 | JWT/Token | Yes |
| GET | `/api/v1/projects/{id}/dependency-graph` | 查询依赖图 | JWT | Yes |
| POST | `/api/v1/dependency-graph/rebuild` | 触发依赖图重建 | JWT | No |
| GET | `/api/v1/health` | 健康检查 | None | Yes |
| GET | `/api/v1/metrics` | Prometheus 指标 | None | Yes |

---

## Section 2: Detailed Design

### 2.1 覆盖率聚合引擎设计

#### Class / Module Diagram

```mermaid
classDiagram
    class CoverageRecord {
        +ProjectID: string
        +BuildID: string
        +TestType: TestTypeEnum
        +FilePath: string
        +ClassName: string
        +MethodName: string
        +LineNumber: uint32
        +BranchID: string
        +Covered: bool
        +ExecutionCount: uint32
        +RecordedAt: time.Time
    }

    class CoverageAggregator {
        +Merge(records []CoverageRecord) CoverageSummary
        +AggregateByModule(records []CoverageRecord) []ModuleCoverage
        +CalculateLineCoverage() float64
        +CalculateBranchCoverage() float64
    }

    class CoverageRepository {
        <<interface>>
        +Write(records []CoverageRecord) error
        +QueryByProject(projectID string, opts QueryOptions) []CoverageRecord
        +QueryCoverageTrend(projectID string, days int) []TrendPoint
    }

    class ClickHouseCoverageRepo {
        +Write(records []CoverageRecord) error
        +QueryByProject(projectID string, opts QueryOptions) []CoverageRecord
    }

    CoverageAggregator --> CoverageRecord : processes
    ClickHouseCoverageRepo ..|> CoverageRepository : implements
```

#### Configuration

```yaml
# 覆盖率聚合引擎配置
coverage_aggregator:
  name: "precision-qa-coverage-engine"
  enabled: true
  retry_count: 3
  timeout: "30s"

  clickhouse:
    host: "${CLICKHOUSE_HOST}"
    port: 9000
    database: "precisionqa"
    table: "coverage_records"
    batch_size: 5000
    flush_interval_ms: 1000

  kafka:
    brokers: "${KAFKA_BROKERS}"
    topic: "precisionqa.coverage.raw"
    consumer_group: "coverage-aggregator"
    max_poll_records: 5000

  aggregation:
    dedup_window_ms: 5000        # 去重窗口，同一 buildID 内重复数据合并
    merge_strategy: "union"       # union: 多类型覆盖取并集
    granularity: ["line", "branch", "method"]
```

#### Error Handling

| Error Code | Description | Recovery Action | Escalation |
|------------|-------------|-----------------|------------|
| `COV_WRITE_TIMEOUT` | ClickHouse 写入超时 | 自动重试 3 次，指数退避 | 持续 5 分钟触发 P1 |
| `COV_SCHEMA_INVALID` | 上报数据格式错误 | 返回 400，记录错误日志 | 按项目统计错误率，超阈值告警 |
| `COV_KAFKA_LAG_HIGH` | Kafka 消费积压 > 100k | 自动触发引擎水平扩容 | 触发 P2 告警 |

**Error Handling Pattern**:
- Kafka 消费者：最多重试 3 次，死信队列（DLQ）兜底
- ClickHouse 写入：批量写入失败时拆分为小批次重试
- 超过重试次数的记录打入错误队列，人工审查

### 2.2 依赖图构建引擎设计

#### Interface Definition

```
Interface: DependencyGraphEngine

Methods:
  BuildIncremental(projectID string, changedFiles []string) -> GraphBuildResult
    Description: 增量分析变更文件的依赖关系，更新 Neo4j 中对应节点和边
    Preconditions: projectID 已注册，changedFiles 均为有效路径
    Postconditions: Neo4j 中相关节点和边已更新
    Raises: GraphBuildError, Neo4jConnectionError

  QueryImpact(projectID string, changedMethods []string, depth int) -> ImpactResult
    Description: 查询变更方法的上下游依赖，返回受影响模块和关联测试集
    Preconditions: 依赖图已构建，changedMethods 不为空
    Postconditions: 返回影响范围和风险评分
    Raises: QueryTimeoutError, GraphNotFoundError

  GetDependencyGraph(projectID string, rootNode string) -> GraphData
    Description: 获取指定节点的依赖子图（用于可视化）
    Preconditions: 节点存在于图中
    Postconditions: 返回 D3.js 可渲染格式的图数据
    Raises: NodeNotFoundError
```

#### State Management

- **State Type**: Stateful（Neo4j 持久化依赖图状态）
- **Persistence**: Neo4j Graph Database
- **Consistency Model**: Eventual（增量更新异步执行，查询时可能读到略旧数据）
- **State Transitions**:

```mermaid
stateDiagram-v2
    [*] --> GraphNotBuilt
    GraphNotBuilt --> Building : TriggerBuild
    Building --> GraphReady : BuildSuccess
    Building --> BuildFailed : BuildError
    BuildFailed --> Building : RetryBuild
    GraphReady --> IncrementalUpdate : PRTrigger
    IncrementalUpdate --> GraphReady : UpdateSuccess
    GraphReady --> [*]
```

### 2.3 影响分析与推荐引擎设计

#### 影响分析算法实现

```go
// 影响分析核心逻辑（伪代码）
func AnalyzeImpact(projectID string, gitDiff GitDiff) ImpactResult {
    // Step 1: 解析 git diff，提取变更方法列表
    changedMethods := ParseDiff(gitDiff)

    // Step 2: Neo4j 图遍历，查询上下游依赖（BFS，深度限制 3）
    cypher := `
        MATCH (start:CodeUnit {projectId: $projectId})
        WHERE start.methodName IN $changedMethods
        MATCH path = (start)-[:DEPENDS_ON*..3]->(affected:CodeUnit)
        RETURN DISTINCT affected.filePath, affected.className, affected.methodName
    `
    affectedUnits := neo4j.Query(cypher, {projectId, changedMethods})

    // Step 3: 风险评分计算
    riskScore := CalculateRisk(changedMethods, affectedUnits, gitDiff.Stats)

    // Step 4: 查询覆盖变更代码的测试用例（ClickHouse）
    sql := `
        SELECT DISTINCT test_case_id, test_name, test_type
        FROM coverage_records
        WHERE project_id = ? AND (file_path, method_name) IN affected_units
        GROUP BY test_case_id
    `
    testCases := clickhouse.Query(sql, projectID, affectedUnits)

    return ImpactResult{AffectedUnits: affectedUnits, RiskScore: riskScore, TestCases: testCases}
}
```

---

## Section 3: Security Design

### 3.1 Authentication & Authorization

- **Authentication Method**: JWT（用户 Web Console）+ API Token（CI Plugin）
- **Authorization Model**: RBAC（角色：Admin / ProjectManager / Viewer / CIBot）
- **Token Management**: JWT 有效期 24h，刷新 Token 7 天；API Token 永久有效，可手动吊销
- **Service-to-Service Auth**: K8s ServiceAccount + JWT（引擎间内部调用）

**Role Definitions**:

| Role | Permissions | Scope |
|------|-------------|-------|
| Admin | 全部操作 | 全平台 |
| ProjectManager | 项目配置 / 查看覆盖率 / 管理 Token | 所属项目 |
| Viewer | 只读查看覆盖率报告和推荐结果 | 所属项目 |
| CIBot | 上报覆盖率数据 / 触发影响分析 / 获取推荐 | 指定项目 |

### 3.2 Data Protection

- **Data in Transit**: TLS 1.2+ 强制，CI Plugin 到 API 的通信
- **Data at Rest**: ClickHouse AES-256 加密，PostgreSQL pgcrypto 敏感字段加密
- **PII Handling**: 覆盖率数据包含源码路径（内部敏感信息），按项目 RBAC 控制访问
- **Data Retention**: 覆盖率记录 ClickHouse 保留 365 天，超期自动清理（TTL）
- **Data Classification**: Internal / Confidential（含源码路径数据）

### 3.3 Secret Management

- **Secret Store**: Kubernetes Secret + Vault（敏感配置）
- **Rotation Policy**: API Token 支持手动轮换；数据库密码 90 天自动轮换
- **Access Pattern**: K8s ServiceAccount 绑定 Vault Policy，按最小权限读取
- **Audit Trail**: 所有 Secret 访问记录到 Vault Audit Log

### 3.4 Security Checklist

| Item | Status | Notes |
|------|--------|-------|
| 输入校验（覆盖率数据上报） | ✅ | JSON Schema 校验，防注入 |
| 输出编码防 XSS | ✅ | React 默认 HTML 转义 |
| 所有 API 路由认证 | ✅ | 除 /health /metrics |
| RBAC 权限检查 | ✅ | 中间件层统一执行 |
| TLS 全链路 | ✅ | K8s Ingress TLS 终止 |
| 静态加密 | ✅ | ClickHouse + PostgreSQL |
| Secret 不入源码 | ✅ | 全部通过 K8s Secret/Vault |
| API Token 限流 | ✅ | 100 req/s per project |
| 安全事件日志 | ✅ | 认证失败、越权尝试记录 |
| 依赖漏洞扫描 | ✅ | Trivy CI 集成，CRITICAL 阻断 |
| 最小权限 K8s RBAC | ✅ | 各服务独立 ServiceAccount |
| 网络隔离 NetworkPolicy | ✅ | 禁止跨 Namespace 直接访问 |

---

## Section 4: Performance Design

### 4.1 Performance Requirements

| Metric | Target | Measurement Method | Acceptance |
|--------|--------|--------------------|------------|
| 影响分析 API P50 | < 2 秒 | Prometheus histogram | 99% 请求满足 |
| 影响分析 API P99 | < 10 秒 | Prometheus histogram | 99% 请求满足 |
| 测试推荐 API P99 | < 5 秒 | Prometheus histogram | 99% 请求满足 |
| 覆盖率写入吞吐 | ≥ 10,000 条/秒 | ClickHouse 写入监控 | 压测 10 分钟持续 |
| Web Console P95 加载 | < 2 秒 | Lighthouse CI | 每次 PR 验证 |
| 依赖图增量更新 | < 60 秒 | 任务执行时长监控 | 万文件项目 |
| 内存使用（API 服务） | < 512MB/Pod | K8s Container Metrics | 稳态负载 |

### 4.2 Caching Strategy

- **Cache Layer**: Redis（分析结果缓存）+ 本地内存缓存（热点依赖路径）
- **Cached Data**: 依赖图查询结果、推荐结果、项目覆盖率摘要
- **Invalidation Strategy**: 依赖图更新时失效相关 Cache；覆盖率数据新 Build 后失效

| Cache Key Pattern | Data | TTL | Invalidation Trigger |
|-------------------|------|-----|---------------------|
| `impact:{projectId}:{diffHash}` | 影响分析结果 | 30 分钟 | 依赖图更新 |
| `recommend:{projectId}:{impactHash}` | 推荐结果 | 15 分钟 | 影响分析结果变化 |
| `coverage:summary:{projectId}:{buildId}` | 覆盖率摘要 | 1 小时 | 新 Build 上报 |

### 4.3 Optimization Patterns

- **Neo4j 查询**: 对 `(project_id, file_path)` 和 `(project_id, method_name)` 建复合索引
- **ClickHouse 写入**: Kafka Consumer 批量消费，每批 5000 条，1 秒 flush
- **依赖图增量**: 只分析 PR 变更文件，不全量重建（大项目全量分析时间不可接受）
- **连接池**: Go 服务使用 PgxPool（PostgreSQL）和 ClickHouse 原生连接池，最大 50 连接
- **压缩**: HTTP Response gzip 压缩，依赖图 JSON 数据体积减小 60-80%

---

## Section 5: Risk Assessment

### 5.1 Risk Register

#### RISK-001: ML 模型冷启动问题

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-001 |
| **Description** | Phase 1 无历史测试执行数据，XGBoost 推荐模型无法训练，ML 推荐功能无法启用 |
| **Impact** | Phase 1 推荐准确性依赖规则引擎，无法达到 ML 增强的 95% 缺陷发现率目标 |
| **Probability** | High |
| **Severity** | 🔴 CRITICAL |
| **Mitigation** | Phase 1 规则引擎兜底（召回率 100%，精准率依赖依赖图质量）；Phase 2 积累 3 个月数据后上线 ML 模型 |
| **Contingency** | 向客户明确 Phase 1 为规则引擎，ML 功能为 Phase 2 交付 |
| **Owner** | nishihong |
| **Status** | Open |

#### RISK-002: Neo4j 大型项目图查询性能

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-002 |
| **Description** | 超百万节点的单体项目依赖图，BFS 遍历 3 层时可能超过 10 秒 API 响应目标 |
| **Impact** | 影响分析 API P99 超标，CI 流水线等待时间过长，用户体验差 |
| **Probability** | Medium |
| **Severity** | 🟡 HIGH |
| **Mitigation** | Redis 缓存热点依赖路径；Neo4j 复合索引；限制遍历深度最大 3 层；超时时返回静态分析结果 |
| **Contingency** | 升级 Neo4j Enterprise 版，启用分片；或降级为文件级依赖分析（精度降低但性能可控） |
| **Owner** | techLead |
| **Status** | Open |

---

## Section 6: Implementation Plan

### Phase 1: 存储基础设施搭建

| Task ID | Task Description | Dependency | Effort | Assignee | Status |
|---------|-----------------|------------|--------|----------|--------|
| T-101 | 编写 PostgreSQL Terraform 模块，建库建表 | None | 2d | nishihong | ❌ |
| T-102 | 编写 ClickHouse Terraform 模块，建 coverage_records 表 | None | 2d | nishihong | ❌ |
| T-103 | 编写 Neo4j Terraform 模块，初始化 Schema 和索引 | None | 2d | nishihong | ❌ |
| T-104 | 部署 Kafka + Redis，配置 precisionqa.coverage.raw Topic | None | 1d | nishihong | ❌ |
| T-105 | 存储层联通性验证（读写压测） | T-101,102,103,104 | 1d | nishihong | ❌ |

### Phase 2: 核心引擎开发

| Task ID | Task Description | Dependency | Effort | Assignee | Status |
|---------|-----------------|------------|--------|----------|--------|
| T-201 | 实现 JaCoCo 数据解析和 ClickHouse 写入 pipeline | T-105 | 3d | nishihong | ❌ |
| T-202 | 实现 Istanbul/V8 覆盖率解析和标准化 | T-105 | 2d | nishihong | ❌ |
| T-203 | 实现 Java AST 依赖图提取和 Neo4j 写入 | T-103 | 4d | nishihong | ❌ |
| T-204 | 实现 JS/TS AST 依赖图提取（@typescript-eslint/parser） | T-103 | 3d | nishihong | ❌ |
| T-205 | 实现影响分析引擎（git diff 解析 + Neo4j 图查询 + 风险评分） | T-203,204 | 4d | nishihong | ❌ |
| T-206 | 实现规则引擎推荐（影响分析结果 → 关联测试集查询） | T-205,201 | 3d | nishihong | ❌ |
| T-207 | 实现覆盖率聚合引擎（跨测试类型 merge + 多维度计算） | T-201,202 | 3d | nishihong | ❌ |

### Phase 3: API 服务、Web Console 与 CI 集成

| Task ID | Task Description | Dependency | Effort | Assignee | Status |
|---------|-----------------|------------|--------|----------|--------|
| T-301 | Go API 服务骨架（Router + 中间件 + 健康检查） | T-207 | 2d | nishihong | ❌ |
| T-302 | 实现覆盖率上报 API（/coverage/upload）+ Kafka 写入 | T-301 | 2d | nishihong | ❌ |
| T-303 | 实现影响分析 API（/analysis/impact）+ 推荐 API | T-301,205,206 | 2d | nishihong | ❌ |
| T-304 | React Web Console 骨架 + 覆盖率趋势图表组件 | T-301 | 3d | nishihong | ❌ |
| T-305 | 实现 Jenkins Plugin（调用影响分析 + 推荐 API） | T-302,303 | 3d | nishihong | ❌ |
| T-306 | 实现 GitLab CI 集成脚本 | T-302,303 | 2d | nishihong | ❌ |
| T-307 | 端到端集成测试（Java 项目全链路验证） | T-301~306 | 3d | nishihong | ❌ |

### Dependencies Graph

```mermaid
graph LR
    T101[T-101: PostgreSQL] --> T105[T-105: 存储验证]
    T102[T-102: ClickHouse] --> T105
    T103[T-103: Neo4j] --> T105
    T104[T-104: Kafka+Redis] --> T105
    T105 --> T201[T-201: JaCoCo 解析]
    T105 --> T202[T-202: Istanbul 解析]
    T103 --> T203[T-203: Java 依赖图]
    T103 --> T204[T-204: JS/TS 依赖图]
    T203 --> T205[T-205: 影响分析引擎]
    T204 --> T205
    T205 --> T206[T-206: 规则引擎推荐]
    T201 --> T207[T-207: 覆盖率聚合]
    T202 --> T207
    T207 --> T301[T-301: API 服务骨架]
    T206 --> T303[T-303: 影响分析 API]
    T301 --> T302[T-302: 覆盖率上报 API]
    T301 --> T303
    T301 --> T304[T-304: Web Console]
    T302 --> T305[T-305: Jenkins Plugin]
    T303 --> T305
    T302 --> T306[T-306: GitLab CI]
    T303 --> T306
    T305 --> T307[T-307: E2E 测试]
    T306 --> T307

    style T101 fill:#e1f5ff
    style T205 fill:#e8f5e9
    style T301 fill:#fff4e1
```

### Effort Estimation

| Phase | Tasks | Total Effort | Critical Path |
|-------|-------|--------------|---------------|
| Phase 1: 存储基础设施 | 5 | 8 天 | Yes（T-101~T-105 串行阻塞后续） |
| Phase 2: 核心引擎 | 7 | 22 天 | Yes（T-205 影响分析是关键路径） |
| Phase 3: API 和集成 | 7 | 17 天 | Yes（T-307 E2E 测试验收） |
| **Total** | **19** | **47 天** | **约 12 周（含并行）** |

**Critical Path**: T-101~T-105 → T-201/203 → T-205 → T-206 → T-301 → T-303 → T-307

**Estimated Timeline**: 2026-04-25 to 2026-07-18（12 周）

---

## Section 7: Testing Strategy

### Unit Tests

- **Scope**: 所有核心算法（AST 解析、图遍历、覆盖率 merge、风险评分计算）
- **Tools**: Go testing + testify（API 服务）；JUnit 5（Java Agent）；Jest（JS SDK）
- **Coverage Target**: 核心引擎路径覆盖率 ≥ 80%
- **Mocking Strategy**: Neo4j/ClickHouse 使用 testcontainers 集成测试，不 Mock

### Integration Tests

- **Scope**: 覆盖率上报 → Kafka → ClickHouse 全链路；影响分析 → Neo4j 图查询；推荐 API
- **Tools**: testcontainers（Go）；Docker Compose 启动真实 Neo4j/ClickHouse/Kafka

**Key Integration Scenarios**:

1. Java 项目提交 JaCoCo 覆盖率数据 → Kafka → ClickHouse → 查询 API 返回正确覆盖率
2. git diff 提交 → 影响分析 → Neo4j 查询 → 推荐 API 返回精简测试集
3. PR 触发 Jenkins Plugin → 推荐执行 → 覆盖率下降 → CI 门禁拦截合并

### End-to-End (E2E) Tests

- **Scope**: 从 git push 到 CI 门禁决策的完整链路
- **Tools**: 真实 Jenkins 实例 + PrecisionQA staging 环境 + 种子项目
- **Environment**: Staging 环境

### Performance Tests

**Load Test Scenarios**:

| Scenario | Concurrent Users | Duration | Success Criteria |
|----------|-----------------|----------|------------------|
| 覆盖率数据上报压测 | 100 并发写 | 10 分钟 | 吞吐 ≥ 10k/s，P99 < 2s |
| 影响分析并发请求 | 50 并发 | 5 分钟 | P99 < 10s，0 超时错误 |
| Web Console 并发用户 | 200 用户 | 5 分钟 | P95 < 2s |

### Test Coverage Summary

| Component | Unit Tests | Integration Tests | E2E Tests | Perf Tests |
|-----------|------------|-------------------|-----------|------------|
| JaCoCo 解析引擎 | ✅ | ✅ | ✅ | ❌ |
| 依赖图构建引擎 | ✅ | ✅ | ✅ | ✅ |
| 影响分析引擎 | ✅ | ✅ | ✅ | ✅ |
| 推荐引擎 | ✅ | ✅ | ✅ | ✅ |
| 覆盖率聚合引擎 | ✅ | ✅ | ❌ | ✅ |
| REST API 层 | ✅ | ✅ | ✅ | ✅ |
| Web Console | ❌ | ❌ | ✅ | ❌ |

---

## Section 8: Monitoring & Observability

### Metrics to Track

**RED Metrics (Request-oriented)**:

| Metric | Type | Source | Alert Threshold |
|--------|------|--------|-----------------| 
| 覆盖率数据上报速率 | Counter | Kafka Consumer | 速率下跌 > 50% |
| 影响分析 API 错误率 | Counter | Go Prometheus | > 1% of requests |
| 影响分析 P50/P99 延迟 | Histogram | Go Prometheus | P99 > 30s |

**USE Metrics (Resource-oriented)**:

| Metric | Type | Source | Alert Threshold |
|--------|------|--------|-----------------| 
| Neo4j 查询队列深度 | Gauge | Neo4j JMX | > 100 |
| ClickHouse 磁盘使用 | Gauge | Node Exporter | > 80% |
| Kafka 消费者 Lag | Gauge | Kafka Exporter | > 100,000 |
| API 服务内存 | Gauge | K8s Metrics | > 80% Limit |

**Business Metrics**:

| Metric | Type | Source | Alert Threshold |
|--------|------|--------|-----------------| 
| 推荐用例集缺陷发现率 | Gauge | PrecisionQA 内部计算 | < 90% 持续 7 天 |
| 平均测试执行量削减率 | Gauge | CI 执行统计 | < 40% 削减率 |

### Alerting Rules

| Alert Name | Condition | Severity | Channel | Response Time |
|------------|-----------|----------|---------|---------------|
| CoverageWriteFailure | 写入失败率 > 1% 持续 5 分钟 | 🔴 P1 | PagerDuty | 15 分钟 |
| ImpactAnalysisLatencyHigh | P99 > 30s 持续 5 分钟 | 🟡 P2 | Slack #precisionqa-alerts | 1 小时 |
| KafkaLagHigh | Consumer Lag > 100k | 🟡 P2 | Slack #precisionqa-alerts | 1 小时 |
| Neo4jDiskWarning | 磁盘使用 > 80% | 🟢 P3 | Slack #precisionqa-alerts | 次日处理 |

### Dashboard Design

**Dashboard**: PrecisionQA - 平台健康总览

**Widget Layout**:
- **Row 1**: 覆盖率写入速率（折线图） | 影响分析 P99 延迟（折线图带阈值线）
- **Row 2**: Kafka Lag 趋势 | Neo4j 查询耗时分布（热力图）
- **Row 3**: 活跃告警列表 | 近期部署时间线
- **Row 4**: Top 10 项目覆盖率趋势表 | 推荐准确率趋势

---

## Section 9: Dependencies

### Internal Dependencies

| Dependency | Type | Path / Location | Owner | Status |
|------------|------|-----------------|-------|--------|
| K8s 集群 | 基础设施 | `infrastructure/k8s/` | 基础设施团队 | ✅ Ready |
| CI 平台（Jenkins/GitLab） | 平台 | 现有 CI 基础设施 | DevOps 团队 | ✅ Ready |
| 监控基础设施（Prometheus+Grafana） | 监控 | `infrastructure/monitoring/` | 基础设施团队 | ✅ Ready |
| 混沌测试平台 API | 接口 | `docs/specs/chaos_testing/` | 混沌平台团队 | ❌ Pending（Phase 3） |
| 全链路压测平台 API | 接口 | `docs/specs/stress_testing/` | 压测平台团队 | ❌ Pending（Phase 3） |

### External Dependencies

| Dependency | Version | Purpose | Fallback | License |
|------------|---------|---------|----------|---------| 
| JaCoCo | 0.8.11 | Java 代码覆盖率采集 | 无（核心依赖） | EPL 2.0 |
| @typescript-eslint/parser | 6.x | JS/TS AST 解析 | 无（核心依赖） | MIT |
| Neo4j Go Driver | 5.x | Neo4j 图数据库访问 | 无（核心依赖） | Apache 2.0 |
| ClickHouse Go Client | 2.x | ClickHouse 列存储访问 | 无（核心依赖） | Apache 2.0 |
| XGBoost | 2.x | ML 推荐模型（Phase 2） | 规则引擎兜底 | Apache 2.0 |

---

## Section 10: Rollout Plan

### Phased Rollout

| Phase | Target | Entry Criteria | Validation | Duration |
|-------|--------|----------------|------------|----------|
| 1 | Dev 环境 | 代码 Review 通过，存储部署就绪 | 存储连通性和 API 健康检查 | 1-2 周 |
| 2 | Test 环境 + 种子项目 | Dev 验证通过，集成测试套件就绪 | 全链路集成测试通过 | 1-2 周 |
| 3 | Staging + 内部 3 项目 | Test 验证通过，安全扫描通过 | 真实覆盖率采集成功率 ≥ 99.9% | 2 周 |
| 4 | Prod 生产环境 | Staging 验收通过，架构师审批 | 覆盖率写入 7 天无 P1 告警 | 持续运营 |

### Rollback Strategy

| Trigger | Rollback Action | Time to Execute | Data Impact |
|---------|----------------|-----------------|-------------|
| 覆盖率写入失败率 > 5% | Helm rollback API 服务到上一版本 | < 10 分钟 | 无（写入失败数据丢失，影响当次 Build） |
| Neo4j 查询全量超时 | 切换为文件级静态分析（降级模式）| < 5 分钟 | 推荐精度下降，但 CI 不中断 |
| 数据不一致（覆盖率错误） | 触发 ClickHouse 数据修复任务 | < 30 分钟 | 仅影响已上报 Build 的历史数据 |

**Rollback Procedure**:

1. 确认回滚触发条件（P1 告警或手动决策）
2. `helm rollback precision-qa-api -n precisionqa` 回滚 API 服务
3. 验证 `/health` 端点和 Grafana 指标恢复正常
4. 通知团队和受影响的 CI 流水线
5. 24 小时内完成 Post-mortem 并更新 Failure Patterns 文档

### Feature Flags

| Flag Name | Purpose | Default | Type | Removal Plan |
|-----------|---------|---------|------|--------------| 
| `ml_recommend_enabled` | 控制是否启用 ML 推荐模型（Phase 2 功能） | false | Boolean | Phase 2 ML 全量验证后删除 |
| `dynamic_dep_graph_enabled` | 控制是否启用运行时调用链分析（Phase 2） | false | Boolean | Phase 2 完成后删除 |

---

## Related Documentation

- **GAP Analysis**: `docs/specs/precision_testing/01_GAP_Analysis_Template.md`
- **Requirements Document**: `docs/specs/precision_testing/02_Requirements_Template.md`
- **Task List**: `docs/specs/precision_testing/04_Task_List_Template.md`
- **GitHub Issue**: #001

---

**Document Version**: 1.0
**Last Updated**: 2026-04-25
**Changes**: 初始 FIP，基于 PrecisionQA 产品方案 v1.0，覆盖 Phase 1 MVP 完整设计

### Review History

| Version | Date | Reviewer | Outcome | Notes |
|---------|------|----------|---------|-------|
| 1.0 | 2026-04-25 | nishihong | ⏳ 待审 | 🔴 CRITICAL 风险条目（RISK-001/002）必须确认 |
| 1.0 | 2026-04-25 | techLead | ⏳ 待审 | 重点审查 Neo4j 查询性能方案和 ClickHouse Schema |
