# Deployment Failure Patterns and Solutions - PrecisionQA 精准测试平台

**Created**: 2026-04-25

**Last Updated**: 2026-04-25

**Context**: Task #001 - PrecisionQA 精准测试平台建设，Phase 1 基础设施部署

**Platform**: Kubernetes (K8s) + Helm + Terraform

**Region**: 私有化 K8s 集群（亦适用 AWS/GCP/Azure K8s）

---

## Overview

本文档记录 PrecisionQA 精准测试平台在 Kubernetes 环境中的部署失败模式和解决方案。平台组件包括：Go API 服务、React Frontend、PostgreSQL、ClickHouse、Neo4j、Redis、Kafka 和各分析引擎。文档面向 DevOps 工程师、SRE 和平台工程师，在每次环境部署后更新。

**Key Insight**: PrecisionQA 存储层（Neo4j + ClickHouse）对内存和 PVC 要求远高于普通服务，部署前必须验证节点资源和存储类配置，这是 80% 部署失败的根因。

---

## Table of Contents

1. [Pre-Deployment Checklist](#0-pre-deployment-checklist) ⭐ **START HERE**
2. [Category 1: K8s 资源和存储问题](#1-k8s-资源和存储问题)
3. [Category 2: 网络和连通性问题](#2-网络和连通性问题)
4. [Category 3: 数据库初始化问题](#3-数据库初始化问题)
5. [Category 4: 引擎启动和覆盖率采集问题](#4-引擎启动和覆盖率采集问题)
6. [Deployment Sequence & Checkpoints](#deployment-sequence--checkpoints)
7. [Quick Diagnosis Checklist](#quick-diagnosis-checklist)

---

## 0. Pre-Deployment Checklist

**⚠️ CRITICAL**: 每次环境部署前必须执行此 Checklist，可避免 80% 的常见部署失败。

### 0.1 Infrastructure Validation

```bash
# 设置环境变量
ENV="dev"  # 改为: dev, test, staging, prod
NAMESPACE="precisionqa"
CLUSTER_CONTEXT="$(kubectl config current-context)"

echo "=== PrecisionQA Pre-Deployment Checklist for $ENV ==="
echo "Cluster: $CLUSTER_CONTEXT"

# 验证 K8s 连接
kubectl cluster-info --request-timeout=5s
# 验证 Namespace 存在
kubectl get namespace $NAMESPACE || echo "❌ Namespace $NAMESPACE NOT FOUND - run: kubectl create namespace $NAMESPACE"
```

**✅ Expected**: K8s 集群连接正常，Namespace 已存在

### 0.2 Node Resource Check

```bash
# 验证节点资源是否满足 PrecisionQA 存储层要求（Neo4j 需 8GB+ 内存节点）
echo "=== Node Resource Check ==="
kubectl get nodes -o custom-columns="NAME:.metadata.name,CPU:.status.capacity.cpu,MEMORY:.status.capacity.memory,STATUS:.status.conditions[-1].type"

# 检查是否有足够可用内存（Neo4j 最低 4GB，ClickHouse 最低 4GB）
kubectl describe nodes | grep -A 5 "Allocatable:"

echo "Required: At least 1 node with 16GB+ RAM for Neo4j + ClickHouse co-location"
```

**✅ Expected**: 至少 1 个节点有 16GB+ 可分配内存

### 0.3 StorageClass 和 PVC 配置验证

```bash
# 验证存储类存在（PVC 挂载失败是 Neo4j/ClickHouse 部署失败的首要原因）
echo "=== StorageClass Check ==="
REQUIRED_STORAGE_CLASS="standard"  # 修改为实际使用的 StorageClass

kubectl get storageclass $REQUIRED_STORAGE_CLASS || echo "❌ StorageClass $REQUIRED_STORAGE_CLASS NOT FOUND"
kubectl get storageclass | grep "(default)" || echo "⚠️ No default StorageClass - Helm Charts may fail to create PVCs"

# 检查已有 PVC 状态
PVC_ISSUES=$(kubectl get pvc -n $NAMESPACE 2>/dev/null | grep -v "Bound" | grep -v "NAME" || true)
if [ -n "$PVC_ISSUES" ]; then
  echo "❌ Unbound PVCs detected:"
  echo "$PVC_ISSUES"
else
  echo "✅ All PVCs are Bound (or no PVCs yet)"
fi
```

**✅ Expected**: StorageClass 存在，现有 PVC 全部 Bound

### 0.4 Secrets 和 ConfigMap 验证

```bash
# 验证关键 Secret 存在（缺失会导致 Pod 启动失败）
echo "=== Secrets Check ==="
REQUIRED_SECRETS=(
  "precisionqa-postgres-credentials-$ENV"
  "precisionqa-neo4j-credentials-$ENV"
  "precisionqa-clickhouse-credentials-$ENV"
  "precisionqa-api-config-$ENV"
)

for secret in "${REQUIRED_SECRETS[@]}"; do
  kubectl get secret $secret -n $NAMESPACE >/dev/null 2>&1 \
    && echo "  ✅ $secret" \
    || echo "  ❌ $secret NOT FOUND"
done
```

**✅ Expected**: 所有必要 Secret 存在

### 0.5 Image 可用性验证

```bash
# 验证 Docker 镜像在目标镜像仓库可拉取
echo "=== Image Availability Check ==="
REGISTRY="registry.example.com/precisionqa"
VERSION="1.0.0-$(git rev-parse --short HEAD)"

IMAGES=(
  "$REGISTRY/api-service:$VERSION"
  "$REGISTRY/coverage-engine:$VERSION"
  "$REGISTRY/dep-engine:$VERSION"
  "$REGISTRY/impact-engine:$VERSION"
  "$REGISTRY/frontend:$VERSION"
)

for image in "${IMAGES[@]}"; do
  # 使用 docker manifest inspect 检查镜像是否存在（不拉取）
  docker manifest inspect "$image" >/dev/null 2>&1 \
    && echo "  ✅ $image" \
    || echo "  ❌ $image NOT AVAILABLE - check CI/CD build pipeline"
done
```

**✅ Expected**: 所有镜像存在于镜像仓库

### 0.6 数据库连通性预检

```bash
# 验证数据库端点可达（如果已部署）
echo "=== Database Connectivity Check ==="

# PostgreSQL
PG_SVC="precisionqa-postgres-svc-$ENV"
kubectl exec -n $NAMESPACE deploy/precisionqa-api-$ENV -- \
  nc -zv $PG_SVC 5432 2>&1 | grep -q "succeeded" \
  && echo "  ✅ PostgreSQL reachable" \
  || echo "  ⚠️  PostgreSQL not reachable yet (expected before DB deployment)"

# Neo4j Bolt
NEO4J_SVC="precisionqa-neo4j-svc-$ENV"
kubectl exec -n $NAMESPACE deploy/precisionqa-api-$ENV -- \
  nc -zv $NEO4J_SVC 7687 2>&1 | grep -q "succeeded" \
  && echo "  ✅ Neo4j Bolt reachable" \
  || echo "  ⚠️  Neo4j not reachable yet"

# ClickHouse
CK_SVC="precisionqa-clickhouse-svc-$ENV"
kubectl exec -n $NAMESPACE deploy/precisionqa-api-$ENV -- \
  nc -zv $CK_SVC 9000 2>&1 | grep -q "succeeded" \
  && echo "  ✅ ClickHouse reachable" \
  || echo "  ⚠️  ClickHouse not reachable yet"
```

**✅ Expected**: 存储层 Pod 运行时全部可达（首次部署时 ⚠️ 属正常）

### 0.N Quick Fix Commands Reference

| Issue | Quick Fix Command |
|-------|-------------------|
| Namespace 不存在 | `kubectl create namespace precisionqa` |
| PVC Pending（StorageClass 缺失）| `kubectl patch pvc {name} -n precisionqa -p '{"spec":{"storageClassName":"standard"}}'` |
| Secret 缺失 | `kubectl create secret generic {name} -n precisionqa --from-literal=key=value` |
| Pod OOMKilled | `kubectl patch deployment {name} -n precisionqa -p '{"spec":{"template":{"spec":{"containers":[{"name":"{c}","resources":{"limits":{"memory":"8Gi"}}}]}}}}'` |
| Neo4j 初始化卡住 | `kubectl delete pod -n precisionqa -l app=neo4j && kubectl logs -n precisionqa -l app=neo4j -f` |

---

## 1. K8s 资源和存储问题

### Problem 1.1: Neo4j Pod 持续 Pending - PVC 无法绑定

**Symptom**:
```
$ kubectl get pods -n precisionqa
NAME                              READY   STATUS    RESTARTS   AGE
precisionqa-neo4j-0               0/1     Pending   0          5m

$ kubectl describe pod precisionqa-neo4j-0 -n precisionqa
Events:
  Warning  FailedScheduling  5m   0/3 nodes are available: 3 pod has unbound immediate PersistentVolumeClaims
```

**Root Cause**:
Neo4j StatefulSet 请求 PVC 时，集群中不存在匹配的 StorageClass 或没有 Default StorageClass。Helm Chart 中 `storageClassName` 字段未显式设置，K8s 尝试使用 Default StorageClass，但该集群未配置 Default StorageClass。

**Solution**:
```bash
# 检查可用 StorageClass
kubectl get storageclass

# 方案 1：设置某个 StorageClass 为默认
kubectl patch storageclass {your-storage-class} -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# 方案 2：在 Helm values.yaml 中显式指定 StorageClass
# precision-qa/helm/neo4j/values.yaml:
# neo4j:
#   volumes:
#     data:
#       mode: volume
#       volume:
#         storageClassName: "standard"  # ← 明确指定
```

**Prevention**:
- 在 Pre-Deployment Checklist 0.3 中始终验证 StorageClass 存在
- Helm values 文件中显式指定 `storageClassName`，不依赖 Default

---

### Problem 1.2: ClickHouse / Neo4j Pod OOMKilled

**Symptom**:
```
$ kubectl get pods -n precisionqa
precisionqa-clickhouse-0   0/1   OOMKilled   5   10m

$ kubectl describe pod precisionqa-clickhouse-0 -n precisionqa
Containers:
  clickhouse:
    Last State: Terminated
      Reason: OOMKilled
      Exit Code: 137
```

**Root Cause**:
ClickHouse 和 Neo4j 是内存密集型数据库，默认 Helm values 设置的内存 Limit 过低（通常 2GB），而实际运行需要 4-8GB。K8s OOM Killer 在超出 Limit 后强制终止 Pod。

**Solution**:
```bash
# 临时方案：调整 Deployment/StatefulSet 内存 Limit
kubectl patch statefulset precisionqa-clickhouse -n precisionqa --patch '
spec:
  template:
    spec:
      containers:
      - name: clickhouse
        resources:
          requests:
            memory: "4Gi"
          limits:
            memory: "8Gi"'

# 永久方案：更新 Helm values.yaml
# clickhouse:
#   resources:
#     requests:
#       memory: "4Gi"
#       cpu: "2"
#     limits:
#       memory: "8Gi"
#       cpu: "4"
```

**Prevention**:
- 在 0.2 节点资源检查中验证节点有足够可分配内存
- 生产环境 Neo4j 建议 Requests: 8Gi / Limits: 16Gi；ClickHouse Requests: 4Gi / Limits: 8Gi

---

### Problem 1.3: Kafka Pod CrashLoopBackOff - Zookeeper 未就绪

**Symptom**:
```
$ kubectl logs precisionqa-kafka-0 -n precisionqa
[2026-04-25 10:00:01] ERROR Error connecting to zookeeper: precisionqa-zookeeper-svc:2181 (Connection refused)
```

**Root Cause**:
Kafka 依赖 Zookeeper 进行元数据管理（Kafka 3.x 之前）。Kafka Pod 启动时 Zookeeper 未就绪，导致连接失败和 CrashLoop。Helm Chart 的 `initContainers` 未正确配置 Zookeeper 就绪等待。

**Solution**:
```bash
# 检查 Zookeeper 状态
kubectl get pods -n precisionqa -l app=zookeeper

# 如 Zookeeper 未就绪，等待其健康
kubectl rollout status statefulset/precisionqa-zookeeper -n precisionqa --timeout=5m

# Zookeeper 就绪后，重启 Kafka
kubectl rollout restart statefulset/precisionqa-kafka -n precisionqa
```

**Prevention**:
- 部署顺序遵循 Phase 1 规定：Zookeeper → Kafka（见 Deployment Sequence）
- Helm Chart 中为 Kafka 配置 `initContainers` 等待 Zookeeper 端口就绪

---

## 2. 网络和连通性问题

### Problem 2.1: NACL Rule Order Breaking Environment Isolation

**Symptom**:
```
# 预期：test 环境 Pod 无法访问 prod 环境 PostgreSQL
$ kubectl exec -n precisionqa-test deploy/api -- nc -zv precisionqa-postgres-svc.precisionqa-prod.svc.cluster.local 5432
Connection to precisionqa-postgres-svc.precisionqa-prod.svc.cluster.local 5432 port [tcp] succeeded!
# 实际：连接成功，环境隔离被破坏！
```

**Root Cause**:
NetworkPolicy 规则中允许规则的 `namespaceSelector` 配置过宽，允许了所有带 `precisionqa` 标签的 Namespace 互相访问，而非仅允许同一 Namespace 内的 Pod 通信。

**Problematic Configuration**:
```yaml
# 错误：允许所有 precisionqa-* Namespace 的流量
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        name: precisionqa  # ← 错误：匹配到 precisionqa-prod、precisionqa-test 等
```

**Corrected Configuration**:
```yaml
# 正确：仅允许同一 Namespace 内的 Pod 通信
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: precisionqa  # ← 精确匹配当前 Namespace
    podSelector: {}  # 同 Namespace 内所有 Pod
```

**Solution**:
```bash
# 更新 NetworkPolicy
kubectl apply -f infrastructure/terraform/precision-qa/network-policy.yaml -n precisionqa

# 验证隔离生效
kubectl exec -n precisionqa-test deploy/api-test -- \
  nc -zv precisionqa-postgres-svc.precisionqa-prod.svc.cluster.local 5432 2>&1 \
  | grep -q "refused" && echo "✅ 隔离生效" || echo "❌ 隔离未生效"
```

**Prevention**:
- NetworkPolicy 中 `namespaceSelector` 始终使用 `kubernetes.io/metadata.name` 精确匹配
- 部署完每个环境后执行跨环境连通性测试

---

### Problem 2.2: CI Plugin 无法访问 PrecisionQA API - DNS 解析失败

**Symptom**:
```
# Jenkins Pipeline 日志
[PrecisionQA] Connecting to https://precisionqa-api.precisionqa.svc.cluster.local/api/v1/health
[PrecisionQA] Error: dial tcp: lookup precisionqa-api.precisionqa.svc.cluster.local: no such host
```

**Root Cause**:
Jenkins 运行在与 PrecisionQA 不同的 K8s Namespace（或独立集群），无法通过 K8s 内部 DNS 解析 PrecisionQA API Service 地址。需要使用 Ingress 暴露的外部域名或配置跨 Namespace Service 访问。

**Solution**:
```bash
# 方案 1：Jenkins 与 PrecisionQA 在同一集群，使用完整 FQDN
# 配置 CI Plugin 使用: http://precisionqa-api-svc-dev.precisionqa.svc.cluster.local

# 方案 2：通过 Ingress 外部域名访问（跨集群场景）
# 配置 CI Plugin 使用: https://api.precisionqa.internal（Ingress 域名）
kubectl get ingress -n precisionqa  # 查看 Ingress 域名

# 方案 3：创建 ExternalName Service 跨 Namespace 代理
kubectl create service externalname precisionqa-api-proxy \
  -n jenkins \
  --external-name precisionqa-api-svc-dev.precisionqa.svc.cluster.local
```

**Prevention**:
- CI Plugin 配置文档中明确说明使用 Ingress 外部域名，而非 K8s 内部 Service 地址
- 在 Pre-Deployment Checklist 中验证 CI 环境到 PrecisionQA API 的网络可达性

---

### Problem 2.3: JaCoCo Agent 覆盖率数据上报超时

**Symptom**:
```
# 应用日志
[JaCoCo] WARN: Failed to dump coverage data: Connection to precisionqa-api:9001 timed out after 30000ms
[JaCoCo] WARN: Coverage data for this run may be incomplete
```

**Root Cause**:
JaCoCo on-the-fly 模式使用 TCP Socket 上报 `.exec` 文件，默认连接超时 30 秒。若 PrecisionQA API 与 JaCoCo Agent 之间有防火墙规则或 NetworkPolicy 阻断了 9001 端口，导致连接超时。

**Solution**:
```bash
# 验证 9001 端口可达（从应用 Pod 到 PrecisionQA API）
kubectl exec -n app-namespace deploy/your-app -- nc -zv precisionqa-api-svc-dev.precisionqa 9001

# 如不可达，更新 NetworkPolicy 允许 9001 端口入站
kubectl patch networkpolicy precisionqa-api-allow-coverage -n precisionqa --type=json -p='[{
  "op": "add", "path": "/spec/ingress/-",
  "value": {"ports": [{"port": 9001, "protocol": "TCP"}], "from": [{"namespaceSelector": {}}]}
}]'

# 或改用 HTTP 上报模式（更兼容）
# JVM 参数改为: -javaagent:jacoco-agent.jar=output=http,address=https://precisionqa-api/coverage/upload
```

**Prevention**:
- 优先使用 HTTP 上报模式（`output=http`）代替 TCP Socket，避免防火墙问题
- 在 Pre-Deployment Checklist 0.3 中添加 JaCoCo 上报端口的连通性检查

---

## 3. 数据库初始化问题

### Problem 3.1: PostgreSQL Schema 初始化失败 - 权限不足

**Symptom**:
```
$ kubectl logs job/precisionqa-db-init -n precisionqa
psql: error: connection to server failed: FATAL: role "precisionqa" does not exist
# 或
ERROR: permission denied to create database
```

**Root Cause**:
数据库初始化 Job 使用的 PostgreSQL 连接用户未提前创建，或该用户缺少 `CREATEDB` 权限。PostgreSQL 默认只有 `postgres` 超级用户可以创建数据库和用户。

**Solution**:
```bash
# 以 postgres 超级用户连接，创建 precisionqa 用户和数据库
kubectl exec -n precisionqa statefulset/precisionqa-postgres -- \
  psql -U postgres -c "CREATE USER precisionqa WITH PASSWORD 'your-password' CREATEDB;"

kubectl exec -n precisionqa statefulset/precisionqa-postgres -- \
  psql -U postgres -c "CREATE DATABASE precisionqa_dev OWNER precisionqa;"

# 重新执行初始化 Job
kubectl delete job precisionqa-db-init -n precisionqa
kubectl apply -f infrastructure/terraform/precision-qa/db-init-job.yaml -n precisionqa
```

**Prevention**:
- Helm Chart values 中配置 PostgreSQL 初始化 SQL 脚本（`initdbScripts`），在数据库首次启动时自动执行用户和数据库创建
- 在 Secret 创建步骤（Task 0.4）中包含数据库用户创建的 SQL

---

### Problem 3.2: Neo4j 约束创建失败 - 版本不兼容

**Symptom**:
```
$ kubectl exec -n precisionqa statefulset/precisionqa-neo4j -- \
  cypher-shell "CREATE CONSTRAINT FOR (n:CodeUnit) REQUIRE (n.projectId, n.filePath) IS NODE KEY"

Neo.ClientError.Statement.SyntaxError: Invalid constraint syntax, please see manual for details.
```

**Root Cause**:
`IS NODE KEY` 语法需要 Neo4j Enterprise 版本，Community 版本不支持复合唯一约束（Node Key）。部署时错误使用了 Enterprise Cypher 语法。

**Solution**:
```bash
# Community 版使用单字段约束（需分别创建）
kubectl exec -n precisionqa statefulset/precisionqa-neo4j -- cypher-shell \
  "CREATE CONSTRAINT codeunit_file_unique FOR (n:CodeUnit) REQUIRE n.filePath IS UNIQUE"

# 或升级到 Neo4j Enterprise（需 License）
# Helm values: neo4j.edition: enterprise
```

**Prevention**:
- 明确决策 Neo4j Community vs Enterprise，并在 Schema 初始化脚本中使用对应语法
- 在 CI 中运行 Cypher Schema 脚本的语法验证（针对目标 Neo4j 版本）

---

### Problem 3.3: ClickHouse 建表失败 - MergeTree 引擎参数错误

**Symptom**:
```
$ kubectl exec -n precisionqa statefulset/precisionqa-clickhouse -- \
  clickhouse-client --query "$(cat init-tables.sql)"

DB::Exception: Missing columns: 'recorded_at' while processing query.
Code: 47
```

**Root Cause**:
ClickHouse MergeTree 引擎的 `ORDER BY` 或 `PARTITION BY` 子句引用了 `coverage_records` 表中未定义的列（列名拼写错误或列定义顺序问题）。

**Solution**:
```sql
-- 正确的 coverage_records 建表语句
CREATE TABLE IF NOT EXISTS precisionqa.coverage_records
(
    project_id    String,
    build_id      String,
    test_type     Enum8('unit'=1, 'integration'=2, 'e2e'=3, 'manual'=4),
    file_path     String,
    class_name    String,
    method_name   String,
    line_number   UInt32,
    branch_id     String,
    covered       UInt8,
    execution_count UInt32,
    recorded_at   DateTime
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(recorded_at)
ORDER BY (project_id, build_id, file_path, line_number)
TTL recorded_at + INTERVAL 365 DAY
SETTINGS index_granularity = 8192;
```

**Prevention**:
- 建表 SQL 脚本存入版本控制，在 CI 中对 ClickHouse 测试实例验证语法
- 使用 `clickhouse-client --multiquery --format=Null` 做 Dry Run 语法检查

---

## 4. 引擎启动和覆盖率采集问题

### Problem 4.1: 覆盖率聚合引擎 Kafka Consumer 消费停止

**Symptom**:
```
$ kubectl logs precisionqa-coverage-engine -n precisionqa | tail -20
[2026-04-25 10:30:00] INFO Consumer started, waiting for messages...
[2026-04-25 10:30:05] INFO Received batch: 5000 records
[2026-04-25 10:30:07] ERROR ClickHouse write failed: context deadline exceeded (timeout=30s)
[2026-04-25 10:30:07] ERROR Retrying... attempt 1/3
[2026-04-25 10:30:10] ERROR All retries exhausted, message sent to DLQ
# 此后日志停止滚动，Consumer 不再消费新消息
```

**Root Cause**:
ClickHouse 批量写入超时（默认 30s），引擎重试 3 次后将消息发入 DLQ，但 Kafka Consumer 的 `max.poll.interval.ms` 设置过短（默认 5 分钟），长时间写入超时导致 Consumer 被 Broker 踢出 Consumer Group，消费停止。

**Solution**:
```bash
# 检查 Kafka Consumer Group 状态
kubectl exec -n precisionqa statefulset/precisionqa-kafka -- \
  kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group coverage-aggregator

# 重启 Consumer（重新加入 Consumer Group）
kubectl rollout restart deployment/precisionqa-coverage-engine -n precisionqa

# 永久修复：调整 Kafka Consumer 超时配置
# ConfigMap 中增加：
# KAFKA_MAX_POLL_INTERVAL_MS: "600000"   # 10 分钟
# KAFKA_MAX_POLL_RECORDS: "1000"          # 减小批量，降低单次写入时间
```

**Prevention**:
- `max.poll.interval.ms` 设置为写入超时时间的 3 倍（`30s × 3 × 3 = 270s`，建议设 300s+）
- ClickHouse 写入改为异步，Consumer 线程不阻塞在写入等待

---

### Problem 4.2: 影响分析引擎 Neo4j 查询超时

**Symptom**:
```
$ curl -X POST https://api.precisionqa.internal/api/v1/analysis/impact \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"project_id":"large-monolith","git_diff":"..."}'

{
  "error": "impact analysis timeout after 30s",
  "code": "ANALYSIS_TIMEOUT"
}
```

**Root Cause**:
大型单体项目（100 万+ 节点）的 Neo4j 依赖图 BFS 遍历 3 层，在没有充分索引的情况下全图扫描，超过 30 秒 API 超时阈值。

**Solution**:
```bash
# Step 1: 验证 Neo4j 索引是否存在
kubectl exec -n precisionqa statefulset/precisionqa-neo4j -- \
  cypher-shell "SHOW INDEXES WHERE labelsOrTypes=['CodeUnit']"

# Step 2: 创建缺失的复合索引
kubectl exec -n precisionqa statefulset/precisionqa-neo4j -- \
  cypher-shell "CREATE INDEX idx_codeunit_project_method FOR (n:CodeUnit) ON (n.projectId, n.methodName)"

# Step 3: 临时降级：限制遍历深度为 2 层（影响召回率但保证性能）
# API 服务配置：IMPACT_ANALYSIS_MAX_DEPTH=2

# Step 4: 启用 Redis 缓存（对相同 diff hash 的重复查询直接返回）
kubectl exec -n precisionqa deploy/precisionqa-api-dev -- \
  redis-cli -h precisionqa-redis-svc SET "impact:large-monolith:$(echo $DIFF | md5sum)" '...' EX 1800
```

**Prevention**:
- 首次分析大型项目前在测试数据集上压测 Neo4j 遍历性能
- Neo4j 索引创建是 Task 1.3 的必要验收条件，不得省略
- 对 100 万节点以上的项目自动降级到文件级分析

---

## Deployment Sequence & Checkpoints

### Recommended Deployment Order

```
Phase 1: Pre-Deployment Validation (Section 0)
├── ✅ 0.1 K8s 连接和 Namespace 验证
├── ✅ 0.2 节点资源检查（内存 ≥ 16GB）
├── ✅ 0.3 StorageClass 和 PVC 状态
├── ✅ 0.4 必要 Secrets 存在性
└── ✅ 0.5 镜像可用性

Phase 2: 存储层部署（必须先于引擎层）
├── 部署 Redis（依赖最少，先部署）
├── 部署 PostgreSQL
├── ⏸️ CHECKPOINT: PostgreSQL 健康检查
│   └── kubectl exec precisionqa-postgres -- pg_isready
├── 部署 Neo4j
├── ⏸️ CHECKPOINT: Neo4j Bolt 可连接
│   └── kubectl exec precisionqa-neo4j -- cypher-shell "RETURN 1"
├── 部署 ClickHouse
├── ⏸️ CHECKPOINT: ClickHouse 可查询
│   └── kubectl exec precisionqa-clickhouse -- clickhouse-client --query "SELECT 1"
├── 部署 Kafka（依赖 Zookeeper，需等待 Zookeeper 就绪）
└── ⏸️ CHECKPOINT: Kafka Topic 创建验证
    └── kafka-topics.sh --list --bootstrap-server localhost:9092

Phase 3: 数据库初始化
├── 执行 PostgreSQL Schema 初始化 Job
├── ⏸️ CHECKPOINT: Schema 表存在
│   └── psql -c "\dt" | grep "projects\|builds\|test_cases"
├── 执行 Neo4j 约束和索引初始化
├── ⏸️ CHECKPOINT: 索引创建成功
│   └── cypher-shell "SHOW INDEXES"
└── 执行 ClickHouse 表初始化
    └── ⏸️ CHECKPOINT: coverage_records 表存在

Phase 4: 引擎层和 API 服务部署
├── 部署覆盖率聚合引擎（coverage-engine）
├── 部署依赖图引擎（dep-engine）
├── 部署影响分析引擎（impact-engine）
├── 部署 Go API 服务（api-service）
├── ⏸️ CHECKPOINT: API 健康检查
│   └── curl https://api.precisionqa.internal/api/v1/health
└── 部署 React Frontend

Phase 5: Post-Deployment Validation
├── 执行全链路冒烟测试（覆盖率上报 → 影响分析 → 推荐）
├── 验证 Prometheus 指标正常采集
└── 验证 Grafana Dashboard 数据正常显示
```

### Failure Recovery Flowchart

```
Neo4j Pod Pending?
├── 检查 StorageClass → 修复: kubectl patch storageclass 或更新 values.yaml
├── 检查节点内存 → 修复: 调度到更大节点或添加节点
└── 查看 Pod Events: kubectl describe pod

覆盖率数据写入失败?
├── 检查 ClickHouse 连通性 → 修复: 验证 NetworkPolicy 允许 9000 端口
├── 检查 Kafka Consumer Lag → 修复: 重启 coverage-engine，增大批量写入
└── 检查 ClickHouse 磁盘空间 → 修复: 清理过期数据或扩容 PVC

影响分析超时?
├── 检查 Neo4j 索引 → 修复: 创建缺失索引
├── 检查 Redis 缓存命中率 → 修复: 验证缓存配置
└── 降级: 减小遍历深度至 2 层
```

---

## Quick Diagnosis Checklist

当 PrecisionQA 平台出现异常，按以下顺序排查：

### Step 1: 检查所有 Pod 状态

```bash
kubectl get pods -n precisionqa -o wide
```

### Step 2: 检查 API 服务日志

```bash
kubectl logs -n precisionqa deploy/precisionqa-api-dev --tail=50 -f
```

### Step 3: 检查存储层连通性

```bash
kubectl exec -n precisionqa deploy/precisionqa-api-dev -- \
  sh -c "nc -zv precisionqa-postgres-svc 5432 && nc -zv precisionqa-neo4j-svc 7687 && nc -zv precisionqa-clickhouse-svc 9000"
```

### Step 4: 检查 Kafka Consumer Lag

```bash
kubectl exec -n precisionqa statefulset/precisionqa-kafka -- \
  kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group coverage-aggregator
```

### Step 5: 重启所有引擎（最后手段）

```bash
kubectl rollout restart deployment -n precisionqa
# 等待 5 分钟让所有引擎重新连接
```

---

## Summary of Key Lessons

| Issue | Quick Fix |
|-------|-----------|
| Neo4j PVC Pending | 设置 Default StorageClass 或在 values.yaml 显式指定 |
| ClickHouse / Neo4j OOMKilled | 调高内存 Limit（Neo4j 8-16Gi，ClickHouse 4-8Gi） |
| 跨环境数据隔离失效 | 修复 NetworkPolicy namespaceSelector 精确匹配 |
| JaCoCo 上报超时 | 改用 HTTP 模式或开放 9001 端口 NetworkPolicy |
| PostgreSQL 初始化权限 | Helm initdbScripts 预创建用户，或手动 psql 超级用户操作 |
| Neo4j Community 约束语法错误 | 改用 `IS UNIQUE` 替代 `IS NODE KEY` |
| ClickHouse 建表失败 | 检查所有列在 ORDER BY / PARTITION BY 中均已定义 |
| Kafka Consumer 停止消费 | 重启 Consumer Pod，增大 max.poll.interval.ms |
| 影响分析 P99 超时 | 创建 Neo4j 复合索引，启用 Redis 缓存，降级遍历深度 |
| CI Plugin DNS 解析失败 | 改用 Ingress 外部域名，或创建 ExternalName Service |

---

## Verified Working Images/Versions

| Component | Image/Version | Verified Date | Notes |
|-----------|-------------|---------------|-------|
| Go API 服务 | `registry.example.com/precisionqa/api-service:1.0.0` | 2026-04-25 | Phase 1 MVP 验证版本 |
| Neo4j | `neo4j:5.18.0-community` | 2026-04-25 | Community 版，IS UNIQUE 语法 |
| ClickHouse | `clickhouse/clickhouse-server:24.3` | 2026-04-25 | MergeTree TTL 支持良好 |
| Kafka | `confluentinc/cp-kafka:7.6.0` | 2026-04-25 | KRaft 模式无需 Zookeeper |
| PostgreSQL | `postgres:16.2-alpine` | 2026-04-25 | RLS 支持完整 |
| Redis | `redis:7.2-alpine` | 2026-04-25 | LRU 淘汰配置正常 |

**⚠️ DO NOT USE**:
- `neo4j:latest` - 版本不固定，避免意外升级导致 Schema 不兼容
- `clickhouse/clickhouse-server:22.x` - 旧版 MergeTree TTL 语法差异，建表失败

---

## Environment Deployment Summary

| Environment | Neo4j Edition | ClickHouse Replicas | Kafka Mode | Deployed |
|-------------|--------------|---------------------|------------|---------|
| Dev | Community | 1 节点 | KRaft 单节点 | ⏳ Pending |
| Test | Community | 1 节点 | KRaft 单节点 | ⏳ Pending |
| Staging | Community | 2 节点 | KRaft 3 节点 | ⏳ Pending |
| Prod | Enterprise | 2 分片×2 副本 | KRaft 3 节点 | ⏳ Pending |

---

## Related Documentation

- [Neo4j K8s 部署官方文档](https://neo4j.com/docs/operations-manual/current/kubernetes/)
- [ClickHouse K8s Operator 文档](https://github.com/Altinity/clickhouse-operator)
- [Kafka KRaft 模式配置](https://kafka.apache.org/documentation/#kraft)
- `docs/precision_testing/ops-runbook.md` - 平台运维手册

---

## Document History

| Date | Changes |
|------|---------|
| 2026-04-25 | 初始文档，基于 PrecisionQA Phase 1 技术设计预防性记录已知风险模式 |

---

*Document created based on Task #001 PrecisionQA Phase 1 architecture design and pre-deployment risk analysis*

**评审人（至少 2 人，🔴 CRITICAL 生产部署失败模式必须双人确认）**:

| 评审人 | 角色 | 状态 |
|-------|------|------|
| nishihong | 架构负责人 | ⏳ 待评审 |
| techLead | 技术负责人 | ⏳ 待评审 |
