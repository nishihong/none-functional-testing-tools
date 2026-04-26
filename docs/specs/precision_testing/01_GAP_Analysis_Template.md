# Baseline & GAP Analysis - PrecisionQA 精准测试平台

**Document ID**: GAP_PRECISION_QA

**Issue**: #001 - PrecisionQA 精准测试平台建设

**Created**: 2026-04-25

**Branch**: feature_nishihong

**Status**: Baseline Assessment & Gap Analysis

**Dependencies**: #000 (基础设施与 Kubernetes 集群就绪)

---

## Executive Summary

### Current Baseline Status: 🔴 **大量核心能力缺失，需从零构建**

- **代码覆盖率采集**: 5% (仅部分 Java 项目手工接入 JaCoCo，数据孤立)
- **变更影响分析**: 0% (完全依赖人工经验判断回归范围)
- **智能用例推荐**: 0% (无任何自动化推荐机制)
- **多维覆盖率聚合**: 0% (单元/集成/E2E/手动测试覆盖数据各自独立)
- **CI/CD 质量门禁**: 10% (仅个别项目有覆盖率阈值检查，无统一平台)

### Key Findings

1. ✅ **JaCoCo 社区生态**: 开源成熟，Java Agent 插桩方案可零侵入接入现有项目
2. ✅ **Istanbul/V8 覆盖率 API**: JS/TS 项目已有局部使用，可标准化
3. ✅ **Kubernetes 基础设施**: 容器化部署基础就绪，可承载 PrecisionQA 各引擎
4. ❌ **统一覆盖率数据平台**: 无跨测试类型的覆盖率聚合存储与查询能力
5. ❌ **代码依赖图服务**: 无静态/动态依赖分析引擎和图数据库
6. ❌ **变更影响分析引擎**: 无 git diff → 依赖图查询 → 受影响用例的自动化链路
7. ❌ **智能用例推荐引擎**: 无规则匹配 + ML 预测的推荐机制
8. ❌ **统一 Web Console 与 API**: 无集中式覆盖率可视化与平台服务

### Critical Gap: 缺乏代码级双向追溯与精准测试选择能力

**Requirement** (Issue #001): 构建基于代码分析和机器学习的精准测试平台，实现回归测试执行量降低 60-90%，CI 反馈周期从小时级缩短至分钟级。

#### Option A: 购买商业 SaaS（星云测试 / SeaLights）(Considered but Not Selected)
- **部署方式**: 纯 SaaS，数据上传至第三方
- **Benefits**: 开箱即用，无需自研
- **Not Selected**: 金融/通信客户有私有化强需求；闭源无法定制；与混沌/压测平台无法深度联动

#### Option B: 基于开源生态自研 PrecisionQA ✅ **SELECTED**

**核心技术路线**:
- **插桩引擎**: JaCoCo Agent (Java) + Istanbul/V8 (JS/TS) + gcov (C/C++)
- **依赖图**: 静态 AST 分析 + 运行时调用链采集，Neo4j 图存储
- **推荐引擎**: 规则匹配 + XGBoost/LightGBM ML 模型
- **存储**: PostgreSQL（业务元数据）+ ClickHouse（覆盖率时序）+ Redis（缓存）

**Benefits**:
- ✅ 完全私有化部署，满足金融/通信合规要求
- ✅ 与混沌测试、全链路压测平台深度联动，形成三合一非功能测试体系
- ✅ 基于成熟开源生态（JaCoCo/Istanbul），降低研发风险

**✅ Decision Made**: 自研 PrecisionQA 方案已选定

---

## Section 0: Architecture Comparison

### 0.1 Current Architecture (分散孤立状态)

```
┌─────────────────────────────────────────────────────────────┐
│              各项目 CI 流水线（Jenkins / GitLab CI）           │
│              各自独立执行测试，无统一数据汇聚                    │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               ▼
┌───────────────┐              ┌───────────────┐
│  Java 项目    │              │  JS/TS 项目   │
│  手工 JaCoCo  │              │  局部 Istanbul │
│  报告孤立存储  │              │  无统一汇聚    │
└───────────────┘              └───────────────┘
```

### 0.2 Option A: 商业 SaaS 架构

```
┌─────────────────────────────────────────────────────────────┐
│              第三方 SaaS 平台（数据上传）                      │
└───────────────────────┬─────────────────────────────────────┘
                        │ 数据离境，合规风险
                        ▼
        ┌───────────────────────────────┐
        │   商业 Agent 注入各 CI 流水线  │
        └───────────────────────────────┘
```

### 0.3 Option B: PrecisionQA 自研架构（Selected）

```
┌─────────────────────────────────────────────────────────────┐
│           接入层: Web Console / REST API / IDE Plugin / CI Plugin │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────────────────────┐
        │         平台服务层             │
        │  任务调度 / 认证鉴权 / 通知    │
        └───────────────┬───────────────┘
                        │
        ┌───────────────────────────────┐
        │         分析引擎层             │
        │  插桩 / 依赖图 / 影响分析      │
        │  智能推荐 / 覆盖率聚合         │
        └───────────────┬───────────────┘
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               ▼
┌───────────────┐              ┌───────────────┐
│  PostgreSQL   │              │  Neo4j        │
│  ClickHouse   │              │  Redis        │
└───────────────┘              └───────────────┘
```

**Data Flow** (变更提交 → 精准测试选择):

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant CI as CI/CD 流水线
    participant API as PrecisionQA API
    participant Engine as 分析引擎层
    participant DB as 数据存储层

    Note over Dev,DB: PR 提交触发精准测试选择

    Dev->>CI: 1. git push / PR 创建
    CI->>API: 2. 上报 git diff 信息
    API->>Engine: 3. 触发变更影响分析
    Engine->>DB: 4a. 查询 Neo4j 依赖图
    DB-->>Engine: 5a. 返回受影响模块列表
    Engine->>DB: 4b. 查询关联测试用例
    DB-->>Engine: 5b. 返回用例候选集
    Engine-->>API: 6. 推荐测试子集 + 置信度
    API-->>CI: 7. 返回精准测试执行计划
    CI-->>Dev: 8. 执行精选用例，反馈结果
```

---

## Section 1: Current Architecture Baseline

### 1.1 代码覆盖率采集现状

#### ✅ EXISTING ASSETS

**局部 JaCoCo 接入** (`各 Java 项目 pom.xml`):
```xml
<!-- 仅部分项目手工配置，无统一标准 -->
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.11</version>
</plugin>
```

**现有覆盖率能力**:
- ✅ 部分 Java 项目有 JaCoCo 行覆盖率报告（HTML）
- ✅ 部分 JS 项目集成 Istanbul/nyc 生成本地报告
- ✅ 基础 CI 流水线（Jenkins/GitLab CI）已具备测试执行能力

#### ❌ MISSING 统一覆盖率采集与存储

```bash
# 代码覆盖率采集层（CRITICAL GAP）
- ❌ 无统一的 Agent 分发和配置管理机制
- ❌ 无跨语言（Go / Python / C/C++）覆盖率采集
- ❌ 无覆盖率数据标准化和统一存储（ClickHouse）
- ❌ 无集成测试 / E2E 测试 / 手动测试覆盖率采集
- ❌ 无覆盖率数据与测试用例的关联映射
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 无统一采集能力则后续所有分析引擎均无数据源

### 1.2 变更影响分析能力

#### ✅ EXISTING REFERENCE IMPLEMENTATION (无现成参考，需从零构建)

现有依赖管理工具（Maven/npm）可提供部分静态依赖信息作为参考起点。

#### ❌ MISSING 依赖图与影响分析引擎

```bash
# 依赖图构建引擎（CRITICAL GAP）
- ❌ 无代码静态 AST 分析和 import/module 依赖提取
- ❌ 无运行时调用链采集（方法级动态依赖）
- ❌ 无 Neo4j 图数据库及依赖关系存储
- ❌ 无 git diff → 依赖图节点查询的自动化链路
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 变更影响分析是精准测试选择的核心基础能力

### 1.3 智能用例推荐能力

#### ✅ EXISTING 测试用例资产

现有各项目测试用例结构:
```
各项目测试目录（分散）/
├── src/test/java/          # Java 单元测试
├── tests/                  # JS/TS 单元测试
├── e2e/                    # 部分 E2E 测试（Playwright/Cypress）
└── 手动测试用例（Excel/Jira） # 手动用例，无数字化
```

**现有测试资产**:
- ✅ 各项目已有一定数量的单元测试用例
- ✅ CI 流水线中有基础的测试执行阶段

#### ❌ MISSING 智能推荐引擎

```bash
# 智能用例推荐引擎（CRITICAL GAP）
- ❌ 无测试用例与代码行/方法的精确映射数据库
- ❌ 无规则引擎（基于依赖图的用例关联查询）
- ❌ 无 ML 预测模型（XGBoost/LightGBM 历史数据训练）
- ❌ 无置信度控制机制（PR/Staging/Release 分级阈值）
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 推荐引擎是回归测试量降低 60-90% 的核心交付物

### 1.4 CI/CD 质量门禁 - Integration Layer

#### ✅ EXISTING INTEGRATION

- 现有 Jenkins 和 GitLab CI 流水线可触发测试执行
- 个别项目有硬编码的覆盖率阈值检查脚本

#### ❌ MISSING 统一质量门禁集成

```bash
# CI/CD 质量门禁（HIGH GAP）
- ❌ 无统一的 PR 覆盖率下降检测和拒绝合并机制
- ❌ 无基于风险评分的动态门禁策略
- ❌ 无 GitHub Actions 集成支持
```

**Integration Options**:

**Option 1: CI Plugin 方式**
- PrecisionQA 提供各 CI 平台原生插件
- 优点：用户体验好，集成深度高；缺点：需维护多套插件

**Option 2: 通用 Webhook 方式**
- CI 通过 Webhook 调用 PrecisionQA REST API
- 优点：一套接口覆盖所有 CI 平台；缺点：集成配置略复杂

**GAP SEVERITY**: 🟡 **HIGH** - 不影响核心功能交付，但影响用户采用率

---

## Section 2: PrecisionQA 自研方案分析

### 2.1 核心引擎能力分析

#### ✅ 可复用开源基础

**代码插桩能力**:
- ✅ JaCoCo 0.8.x - Java 覆盖率，成熟稳定，企业级采用广泛
- ✅ Istanbul/V8 Coverage API - JS/TS 覆盖率，与 Jest/Mocha 无缝集成
- ✅ gcov/llvm-cov - C/C++ 覆盖率，GCC/Clang 原生支持

#### ❌ MISSING 平台化能力

```bash
# 平台化能力（CRITICAL GAP）
- ❌ 无覆盖率数据标准化 Schema（跨语言统一数据模型）
- ❌ 无 ClickHouse 时序覆盖率数据存储和查询服务
- ❌ 无跨测试类型覆盖率 merge 算法实现
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 数据层是整个平台的基础

### 2.2 Comparative Analysis

| Aspect | 商业 SaaS (Option A) | 自研 PrecisionQA (Option B) |
|--------|---------------------|---------------------------|
| **部署合规** | 数据离境，金融通信不可用 | 完全私有化，合规 ✅ |
| **定制能力** | 低 - 黑盒 SaaS | 高 - 完全可控 ✅ |
| **三平台联动** | 不支持 | 深度联动混沌+压测 ✅ |
| **成本 (低规模)** | 低 - 按使用付费 | 高 - 初期研发投入大 |
| **成本 (高规模)** | 高 - License 费用线性增长 | 低 - 边际成本低 ✅ |
| **实施时间** | 快 - 周级 | 慢 - 月级 |
| **技术风险** | 低 | 中（ML 模型准确性） |

**Recommendation**: 自研方案是面向企业私有化客户和三平台联动场景的唯一可行路径。

### 2.3 PrecisionQA 实现 GAPs 分解

#### 数据采集层 (ECR Repository, Agent 分发)
```bash
# 数据采集层（CRITICAL GAP）
- ❌ 无统一 Agent 版本管理和分发服务
- ❌ 无多语言覆盖率 SDK（Go/Python/C/C++ 插桩库）
- ❌ 无测试执行器与平台的数据上报协议
```

#### 引擎层 (核心算法实现)
```bash
# 引擎层（CRITICAL GAP）
- ❌ 无 Neo4j 依赖图 Schema 和查询接口
- ❌ 无影响分析算法（图遍历 + 数据流分析）
- ❌ 无 ML 特征工程和模型训练流水线
```

#### 平台服务层 (API + Web Console)
```bash
# 平台服务层（HIGH GAP）
- ❌ 无 Go 核心服务（REST API / WebSocket）
- ❌ 无 React + TypeScript Web Console
- ❌ 无多租户认证鉴权（JWT + RBAC）
```

#### CI/CD 集成层 (Plugin 开发)
```bash
# CI/CD 集成层（HIGH GAP）
- ❌ 无 Jenkins Plugin
- ❌ 无 GitLab CI / GitHub Actions 集成组件
- ❌ 无通用 Webhook 接入协议
```

#### 部署层 (Kubernetes)
```bash
# 部署层（MEDIUM GAP）
- ❌ 无 Helm Chart 和 K8s Operator
- ❌ 无多租户隔离的 Namespace 配置
```

---

## Section 3: Infrastructure GAP Analysis

### 3.1 Networking Infrastructure

#### ✅ EXISTING NETWORKING

**Kubernetes 集群网络** (来自基础设施团队):
- ✅ K8s 集群已就绪，支持 Namespace 隔离
- ✅ Ingress Controller（Nginx）已部署
- ✅ Service Mesh（Istio/Linkerd）可选接入

#### ❌ MISSING 精准测试网络配置

```bash
# 精准测试网络配置（HIGH GAP）
- ❌ 无 PrecisionQA Namespace 和 NetworkPolicy
- ❌ 无 Neo4j / ClickHouse 持久化 PVC 配置
- ❌ 无跨 CI 环境到 PrecisionQA API 的网络可达性规划
```

**GAP SEVERITY**: 🟡 **HIGH** - 需在 Phase 1 基础设施阶段解决

### 3.2 Security Configuration

#### ✅ EXISTING SECURITY PATTERNS

**K8s 安全基线**:
- ✅ RBAC 已启用
- ✅ Pod Security Standards 已配置
- ✅ TLS 证书管理（cert-manager）已就绪

#### ❌ MISSING 精准测试安全配置

```bash
# 精准测试安全配置（HIGH GAP）
- ❌ 无 PrecisionQA 服务账号和最小权限 RBAC
- ❌ 无覆盖率数据访问审计日志
- ❌ 无多租户数据隔离 Row-Level Security（PostgreSQL）
```

**GAP SEVERITY**: 🟡 **HIGH** - 金融客户强合规要求

### 3.3 IAM Roles and Permissions

#### ✅ EXISTING IAM PATTERNS

**K8s ServiceAccount**:
- ✅ 集群 ServiceAccount 框架已就绪
- ✅ Secrets 通过 Vault/K8s Secret 管理

#### ❌ MISSING 精准测试权限配置

```bash
# 精准测试权限配置（HIGH GAP）
- ❌ 无 PrecisionQA 各引擎的 ServiceAccount 定义
- ❌ 无 CI Plugin 访问 API 的 Token 管理机制
- ❌ 无覆盖率数据写权限和读权限的 RBAC 分离
```

**GAP SEVERITY**: 🟡 **HIGH** - 影响平台安全边界

### 3.4 Monitoring and Logging

#### ✅ EXISTING MONITORING

**现有监控基础**:
- ✅ Prometheus + Grafana 已部署
- ✅ ELK/Loki 日志采集已就绪
- ✅ AlertManager 告警路由已配置

#### ❌ MISSING 精准测试监控

```bash
# 精准测试监控（MEDIUM GAP）
- ❌ 无 PrecisionQA 各引擎的 Prometheus 指标暴露
- ❌ 无分析引擎性能（P99 延迟、队列深度）告警
- ❌ 无覆盖率数据采集成功率监控
```

**GAP SEVERITY**: 🟢 **MEDIUM** - Phase 2 完善，不阻塞 MVP

### 3.5 Auto-Scaling Configuration

#### ✅ EXISTING AUTO-SCALING PATTERNS

**K8s HPA**:
- ✅ Horizontal Pod Autoscaler 已启用
- ✅ Metrics Server 已就绪
- ✅ KEDA 可用于事件驱动扩缩容

#### ❌ MISSING 精准测试扩缩容

```bash
# 精准测试扩缩容（MEDIUM GAP）
- ❌ 无分析引擎任务队列的 KEDA 扩缩容配置
- ❌ 无 ClickHouse 集群分片扩容方案
- ❌ 无 Neo4j 读副本扩缩容方案
```

**GAP SEVERITY**: 🟢 **MEDIUM** - MVP 阶段固定副本数，Phase 2 完善

---

## Section 4: Implementation GAP Analysis

### 4.1 Terraform Infrastructure Code

#### ✅ EXISTING TERRAFORM MODULES

**Reference Modules**:
- ✅ `infrastructure/terraform/k8s-namespace/` - Namespace 创建参考
- ✅ `infrastructure/terraform/monitoring/` - Prometheus 监控参考

#### ❌ MISSING PrecisionQA Terraform

```bash
# PrecisionQA Terraform 模块（CRITICAL GAP）
- ❌ 无 Neo4j 图数据库部署模块
- ❌ 无 ClickHouse 列存储部署模块
- ❌ 无 Kafka 消息队列部署模块（测试执行事件处理）
```

**GAP SEVERITY**: 🔴 **CRITICAL** - 存储层是所有引擎的基础

### 4.2 CI/CD Pipeline

#### ✅ EXISTING CI/CD PATTERNS

**现有流水线**:
- ✅ Jenkins 多分支流水线已在用
- ✅ GitLab CI 已在部分项目启用
- ✅ Docker 镜像构建和推送流程已标准化

#### ❌ MISSING PrecisionQA CI/CD

```bash
# PrecisionQA 平台 CI/CD（HIGH GAP）
- ❌ 无 PrecisionQA 各服务的 Dockerfile 和镜像仓库
- ❌ 无平台自身的 CI 测试和发布流水线
- ❌ 无 Helm Chart 发布和版本管理流程
```

**GAP SEVERITY**: 🟡 **HIGH** - 影响平台自身的持续交付能力

### 4.3 Configuration Management

#### ✅ EXISTING CONFIGURATION

**现有配置管理**:
- ✅ ConfigMap / Secret 方式管理环境变量
- ✅ Vault 用于敏感配置管理

#### ❌ MISSING 精准测试配置管理

```bash
# 精准测试配置管理（MEDIUM GAP）
- ❌ 无各引擎的配置 Schema 定义和校验
- ❌ 无多租户置信度阈值配置存储
```

**GAP SEVERITY**: 🟢 **MEDIUM** - MVP 阶段可用硬编码默认值

---

## Section 5: Migration Path Analysis

### 5.1 Option A: 商业 SaaS Migration Path

**Phase 1: 接入**
1. ✅ 签署商业 SaaS 合同
2. ✅ 配置 SaaS Agent 注入现有 CI
3. ✅ 数据上报至云端平台

**（因合规原因不选择此路径）**

### 5.2 Option B: PrecisionQA 自研 Migration Path

**Phase 1: 数据层与采集层**
1. ✅ 部署 PostgreSQL / ClickHouse / Neo4j / Redis / Kafka
2. ✅ 实现 JaCoCo Agent 标准化接入和数据上报
3. ✅ 实现 Istanbul/V8 覆盖率数据采集和上报
4. ✅ 设计覆盖率数据标准化 Schema

**Phase 2: 核心分析引擎**
1. ✅ 实现静态 AST 依赖分析引擎
2. ✅ 实现依赖图 Neo4j 存储和查询接口
3. ✅ 实现 git diff → 影响分析 → 用例关联链路
4. ✅ 实现规则引擎（基础用例推荐）

**Phase 3: 平台服务与 Web Console**
1. ✅ 构建 Go 核心 REST API 服务
2. ✅ 构建 React + TypeScript Web Console
3. ✅ 实现 JWT + RBAC 认证鉴权
4. ✅ 实现 Jenkins/GitLab CI Plugin

**Phase 4: ML 增强与协同**
1. ✅ 训练 XGBoost/LightGBM 用例推荐模型
2. ✅ 实现动态调用链分析增强依赖图
3. ✅ 与混沌测试、全链路压测平台 API 联动
4. ✅ LLM 辅助测试用例生成

### 5.3 Current State -> Target State

**Current Architecture**:
```
各项目 CI
    |
    v
孤立测试执行（无数据汇聚）
    |
    v
人工判断回归范围
```

**Target Architecture**:
```
各项目 CI + PrecisionQA Plugin
    |
    v
统一覆盖率采集 + 依赖图分析
    |
    v
精准测试推荐（减少 60-90% 执行量）
    |
    v
CI 质量门禁（自动拦截低覆盖率合并）
```

### 5.4 Migration Steps (Detailed)

#### Phase 1: 存储基础设施
1. ✅ 部署 `infrastructure/terraform/precision-qa/postgres.tf`
2. ✅ 部署 `infrastructure/terraform/precision-qa/clickhouse.tf`
3. ✅ 部署 `infrastructure/terraform/precision-qa/neo4j.tf`
4. ✅ 部署 `infrastructure/terraform/precision-qa/kafka.tf`
5. ✅ 部署 `infrastructure/terraform/precision-qa/redis.tf`

#### Phase 2: 核心引擎开发
1. ✅ 实现覆盖率数据标准化 Schema 和 ClickHouse 表结构
2. ✅ 实现 JaCoCo 数据解析和入库 pipeline
3. ✅ 实现 Neo4j 依赖图节点/边 Schema 定义
4. ✅ 实现静态 AST 分析器（Java/JS/TS）

#### Phase 3: API 服务与 Web Console
1. ✅ Go 服务骨架（`precision-qa/master/app/`）
2. ✅ REST API 端点（覆盖率查询、影响分析、推荐接口）
3. ✅ React Web Console 骨架（`precision-qa/frontend/`）

#### Phase 4: CI 集成与测试
1. ✅ Jenkins Plugin 开发和测试
2. ✅ GitLab CI 集成脚本
3. ✅ 端到端验收测试（覆盖率采集 → 推荐 → 门禁）

#### Phase 5: ML 增强与生产上线
1. ✅ 收集历史测试执行数据，训练推荐模型
2. ✅ 灰度上线：先在内部项目验证推荐准确性
3. ✅ 逐步推广至全量项目

---

## Section 6: Risk Assessment

### 6.1 High Risk Areas

1. **ML 模型冷启动问题**
   - **Risk**: 新项目无历史测试数据，ML 推荐模型无法训练，早期准确性低
   - **Mitigation**: Phase 1 先用规则引擎兜底；Phase 2 积累 3 个月数据后启用 ML 模型

2. **多语言插桩覆盖完整性**
   - **Risk**: Go/Python/C/C++ 插桩技术栈复杂，实现难度高，可能导致 Phase 2 延期
   - **Mitigation**: Phase 1 优先 Java + JS/TS（覆盖约 80% 工作负载）；其他语言排入 Phase 2

3. **Neo4j 依赖图查询性能**
   - **Risk**: 大型单体项目依赖图节点数百万，图遍历查询可能超时
   - **Mitigation**: 预计算热点路径；启用 Neo4j 企业版分片；加 Redis 缓存依赖计算结果

4. **CI 流水线接入阻力**
   - **Risk**: 各团队 CI 配置差异大，Plugin 接入需要各团队配合修改流水线
   - **Mitigation**: 提供一键接入脚本；先内部 3 个种子项目验证，再推广

### 6.2 Medium Risk Areas

1. **覆盖率数据准确性**
   - **Risk**: JaCoCo on-the-fly 模式在某些 JVM 配置下可能有数据丢失
   - **Mitigation**: 增加数据完整性校验；支持 offline instrumentation 备用模式

2. **ClickHouse 写入吞吐**
   - **Risk**: 大规模并发测试执行时覆盖率数据写入 ClickHouse 可能形成瓶颈
   - **Mitigation**: 通过 Kafka 异步写入缓冲；ClickHouse 批量写入优化

3. **多租户数据隔离**
   - **Risk**: SaaS 模式下不同租户的覆盖率数据需严格隔离，实现复杂
   - **Mitigation**: PostgreSQL Row-Level Security；ClickHouse 租户分区

---

## Section 7: Recommendations

### 7.1 Selected Approach: PrecisionQA 自研方案 ✅ **DECISION MADE**

**Decision**: 基于开源生态（JaCoCo/Istanbul/Neo4j/ClickHouse）自研 PrecisionQA 精准测试平台。

**Rationale**:
1. ✅ **私有化合规**: 金融/通信客户数据不出域，满足监管要求
2. ✅ **三平台协同**: 与混沌测试、全链路压测形成完整非功能测试体系，差异化竞争优势
3. ✅ **开源生态降风险**: JaCoCo 企业级验证，Istanbul V8 原生支持，不重复造轮子
4. ✅ **长期 TCO 优势**: 私有部署无 License 费用线性增长，大规模使用边际成本低
5. ✅ **完全可控定制**: 可针对客户需求扩展规则引擎和质量门禁策略

**Implementation Priority**:
1. **High**: 数据采集层（JaCoCo/Istanbul Agent 标准化接入）
2. **High**: 存储层（ClickHouse / Neo4j / PostgreSQL 部署）
3. **High**: 影响分析引擎和基础用例推荐（规则引擎）
4. **Medium**: Web Console 和 REST API
5. **Low**: ML 推荐模型（Phase 2）

### 7.2 Alternative Approach: 商业 SaaS - Not Selected

**商业 SaaS 的优势**:
1. ✅ **快速上线**: 无需自研，周级接入
2. ✅ **功能成熟**: 商业产品功能完备
3. ✅ **维护成本低**: SaaS 托管，无运维负担

**商业 SaaS was considered but not selected**:
- 数据出域，金融/通信监管明确禁止
- 无法与混沌测试/压测平台深度联动
- 大规模使用 License 费用不可控

---

## Section 8: Success Criteria

### 8.1 MVP（Phase 1）Success Criteria

**Infrastructure**:
- [ ] PostgreSQL / ClickHouse / Neo4j / Redis / Kafka 全部部署就绪
- [ ] K8s Namespace 和 NetworkPolicy 完成配置
- [ ] TLS 证书和认证鉴权服务上线

**Integration**:
- [ ] Java 项目 JaCoCo Agent 零侵入接入，覆盖率数据成功入库 ClickHouse
- [ ] JS/TS 项目 Istanbul 覆盖率数据成功入库
- [ ] Jenkins/GitLab CI Plugin 在 3 个种子项目验证通过

**Performance**:
- [ ] 影响分析 P99 延迟 < 10 秒（万节点依赖图）
- [ ] 覆盖率数据写入吞吐 ≥ 10,000 条/秒（ClickHouse Kafka 写入）
- [ ] Web Console 页面加载 P95 < 2 秒

### 8.2 Phase 2 Success Criteria

**Infrastructure**:
- [ ] ML 训练流水线（Airflow/Argo Workflows）部署就绪
- [ ] 动态调用链采集 Agent 支持 Java + JS/TS

**Integration**:
- [ ] GitHub Actions 集成完成
- [ ] Go/Python 语言覆盖率接入

**Service**:
- [ ] ML 推荐模型在种子项目缺陷发现率 ≥ 95%（置信度 90%）
- [ ] 回归测试执行量相比全量减少 ≥ 60%
- [ ] 与混沌测试平台 API 联动接口联调通过

---

## Section 9: Dependencies

### 9.1 External Dependencies

- **Kubernetes 集群**: 已就绪 - PrecisionQA 所有服务部署基础
- **JaCoCo 0.8.x**: 开源 - Java 插桩引擎核心依赖
- **Istanbul/nyc**: 开源 - JS/TS 插桩引擎核心依赖
- **Neo4j Community/Enterprise**: 商业/开源 - 依赖图存储

### 9.2 Internal Dependencies

- ✅ **基础设施团队**: K8s 集群和网络就绪
- ✅ **CI/CD 平台**: Jenkins/GitLab CI 可集成 Plugin
- ❌ **各研发团队**: 需配合接入 PrecisionQA Agent（种子项目先行）
- ❌ **混沌测试平台**: API 联动接口需协同设计（Phase 2）

### 9.3 Reference Implementations

- **JaCoCo 官方文档**: `https://www.jacoco.org/jacoco/trunk/doc/`
- **Istanbul 覆盖率 API**: `https://github.com/istanbuljs/v8-to-istanbul`
- **Neo4j Cypher 手册**: `https://neo4j.com/docs/cypher-manual/`

---

## Related Documentation

- **产品方案**: `docs/precision_testing/product_solution.md`
- **需求规格**: `docs/specs/precision_testing/02_Requirements_Template.md`
- **功能实现计划**: `docs/specs/precision_testing/03_FIP_Template.md`
- **GitHub Issue**: #001

---

**Document Version**: 1.0
**Last Updated**: 2026-04-25
**Changes**: 初始 GAP 分析，基于 PrecisionQA 产品方案 v1.0
**Next Review**: 2026-05-25

**评审人（至少 2 人，含严重等级项目必审）**:

| 评审人 | 角色 | 严重等级关注点 | 状态 |
|-------|------|-------------|------|
| nishihong | 架构负责人 | 🔴 CRITICAL 全部条目 | ⏳ 待评审 |
| techLead | 技术负责人 | 🔴 引擎层 GAP / 🟡 CI 集成 GAP | ⏳ 待评审 |
| productMgr | 产品经理 | 整体方案方向确认 | ⏳ 待评审 |
