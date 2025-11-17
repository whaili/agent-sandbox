# 01 - 项目概览 (Project Overview)

## 项目基本信息

**agent-sandbox** 是一个 Kubernetes SIG Apps 项目，为管理隔离的、有状态的、单例工作负载（如 AI agent 运行时、开发环境等）提供 `Sandbox` CRD 和控制器。

- **模块名称**: `sigs.k8s.io/agent-sandbox`
- **API Group**: `agents.x-k8s.io/v1alpha1`
- **核心资源**: `Sandbox` (提供稳定的身份标识、持久化存储和生命周期管理)
- **Go 版本**: 1.24.4
- **核心框架**: controller-runtime v0.22.2
- **Kubernetes 版本**: v0.34.1

---

## 目录结构与职责

| 目录 | 主要职责 | 关键文件 |
|------|----------|----------|
| **api/v1alpha1/** | Sandbox CRD 定义，核心 API 类型 | `sandbox_types.go` - Sandbox 资源定义<br>`groupversion_info.go` - API Group 元信息<br>`zz_generated.deepcopy.go` - 自动生成的 DeepCopy 方法 |
| **controllers/** | 核心 Reconciler 逻辑，控制器实现 | `sandbox_controller.go` - SandboxReconciler 主逻辑<br>`sandbox_controller_test.go` - 单元测试 |
| **cmd/agent-sandbox-controller/** | 程序入口点，控制器启动代码 | `main.go` - main 函数，控制器初始化、leader election、metrics、健康检查 |
| **extensions/api/v1alpha1/** | 可选扩展的 CRD 定义 | `sandboxtemplate_types.go` - SandboxTemplate CRD<br>`sandboxclaim_types.go` - SandboxClaim CRD<br>`sandboxwarmpool_types.go` - SandboxWarmPool CRD |
| **extensions/controllers/** | 扩展功能的控制器实现 | `sandboxclaim_controller.go` - SandboxClaim 控制器<br>`sandboxwarmpool_controller.go` - SandboxWarmPool 控制器 |
| **test/e2e/** | 端到端集成测试 | `basic_test.go` - 基础 Sandbox 测试<br>`shutdown_test.go` - 定时删除功能测试<br>`replicas_test.go` - 副本数缩放测试<br>`chromesandbox_test.go` - Chrome 沙箱示例测试 |
| **test/e2e/framework/** | E2E 测试框架和工具 | 自定义 `TestContext`、predicates、client helpers |
| **dev/tools/** | 开发和 CI 工具脚本 (Python) | `create-kind-cluster` - 本地集群创建<br>`deploy-to-kube` - 部署到集群<br>`test-unit`, `test-e2e` - 测试脚本<br>`lint-go` - 代码检查<br>`fix-go-generate` - 代码生成<br>`release` - 发布脚本 |
| **dev/ci/** | CI 流水线脚本 | `presubmits/test-e2e` - CI E2E 测试入口 |
| **k8s/crds/** | Kubernetes CRD YAML 定义 | 自动生成的 CRD manifests |
| **images/agent-sandbox-controller/** | 容器镜像构建定义 | Dockerfile |
| **examples/** | Sandbox 使用示例 | `python-runtime-sandbox/` - Python 运行时沙箱<br>`vscode-sandbox/` - VSCode 开发沙箱<br>`chrome-sandbox/` - Chrome 浏览器沙箱<br>`policy/` - 安全策略示例 |
| **clients/python/** | Python 客户端库 | Python SDK for Sandbox API |
| **site/** | 项目文档站点 (Hugo/Docsy) | `content/` - 文档内容<br>`layouts/` - 页面布局<br>`static/` - 静态资源 |
| **docs/keps/** | Kubernetes Enhancement Proposals | KEP 设计文档 |

---

## 构建与运行方式

### 1. 本地构建

```bash
# 完整构建流程（代码生成 + 编译 + 检查 + 单元测试 + TOC 验证）
make all

# 仅编译二进制文件
make build                # 生成 bin/manager

# 或直接使用 go build
go build -o bin/manager cmd/agent-sandbox-controller/main.go
```

### 2. 代码生成

```bash
# 生成 CRD、RBAC、DeepCopy 方法
make fix-go-generate      # 调用 dev/tools/fix-go-generate

# 或直接使用 go generate
go generate ./...
```

### 3. 本地开发运行

```bash
# 创建本地 KIND 集群并部署控制器（一键完成）
make deploy-kind
# 内部步骤：
#   1. 创建名为 "agent-sandbox" 的 KIND 集群
#   2. 生成 bin/KUBECONFIG
#   3. 推送镜像（带 kind.local/ 前缀）
#   4. 部署控制器到集群

# 删除本地 KIND 集群
make delete-kind
```

### 4. 测试

```bash
# 单元测试（使用 gotestsum，生成 JUnit XML）
make test-unit

# 端到端测试（需要 Kubernetes 集群）
make test-e2e
```

### 5. 代码检查

```bash
# 运行 golangci-lint
make lint-go
```

### 6. 发布

```bash
# 创建发布（使用 goreleaser）
make release TAG=v0.1.0
# 生成 GitHub Release，包含 manifest.yaml 和 extensions.yaml
# 镜像发布到 registry.k8s.io/agent-sandbox/
```

### 7. 文档相关

```bash
# 更新文档目录（TOC）
make toc-update

# 验证 TOC 是否最新
make toc-verify
```

---

## 外部依赖

### 核心框架依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| **sigs.k8s.io/controller-runtime** | v0.22.2 | Kubernetes 控制器框架，提供 Reconciler、Manager、Cache 等核心组件 |
| **k8s.io/api** | v0.34.1 | Kubernetes 核心 API 类型 (Pod, Service, PVC 等) |
| **k8s.io/apimachinery** | v0.34.1 | Kubernetes 元数据类型 (metav1.ObjectMeta, metav1.Condition 等) |
| **k8s.io/client-go** | v0.34.1 | Kubernetes 客户端库 |
| **k8s.io/klog/v2** | v2.130.1 | 结构化日志库 |

### 测试框架

| 依赖 | 版本 | 用途 |
|------|------|------|
| **github.com/stretchr/testify** | v1.11.1 | 测试断言库 (assert, require) |
| **github.com/onsi/ginkgo/v2** | v2.23.3 | BDD 测试框架 |
| **github.com/onsi/gomega** | v1.37.0 | 匹配器库 |

### 其他工具依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| **github.com/prometheus/client_golang** | v1.23.2 | Prometheus metrics 暴露 |
| **go.uber.org/zap** | v1.27.0 | 高性能日志库 |
| **github.com/spf13/pflag** | v1.0.10 | 命令行参数解析 |

### 运行时环境依赖

| 组件 | 说明 |
|------|------|
| **Kubernetes 集群** | v1.34+ 集群，支持 CRD 和 Admission Webhook |
| **容器运行时** | 支持 gVisor、Kata Containers 等隔离运行时（可选） |
| **Persistent Storage** | 支持动态卷供应的 StorageClass（用于 PVC） |

### 开发工具依赖

- **Python 3.x**: dev/tools/ 脚本
- **KIND**: 本地 Kubernetes 集群
- **golangci-lint**: 代码静态检查
- **gotestsum**: 单元测试运行器
- **Hugo/Docsy**: 文档站点生成 (site/)

### 数据库/外部 API

**无**。本项目是纯粹的 Kubernetes 控制器，不依赖外部数据库或 API，所有状态存储在 etcd（通过 Kubernetes API Server）。

---

## 新手阅读顺序

为了快速理解项目架构和核心逻辑，建议按以下顺序阅读代码：

### 第一阶段：理解核心资源定义 (5-10 分钟)

1. **`README.md`** - 了解项目背景、目标、快速开始
2. **`CLAUDE.md`** - 了解项目架构、常用命令、关键模式
3. **`api/v1alpha1/sandbox_types.go`** - 核心！理解 `Sandbox` 资源的结构
   - `SandboxSpec` - 用户可配置字段 (replicas, podTemplate, volumeClaimTemplates, shutdownTime)
   - `SandboxStatus` - 运行时状态 (conditions, serviceFQDN, labelSelector)

### 第二阶段：理解控制器核心逻辑 (30-60 分钟)

4. **`cmd/agent-sandbox-controller/main.go`** - 程序入口点
   - Manager 初始化
   - Leader Election 配置
   - Metrics/HealthProbe 设置
   - 控制器注册 (`SetupWithManager`)

5. **`controllers/sandbox_controller.go`** - **核心！** Reconciler 主逻辑
   - `Reconcile()` - 协调循环入口
   - `reconcilePod()` - Pod 创建/更新逻辑
   - `reconcileService()` - Headless Service 创建逻辑
   - `reconcilePVCs()` - PVC 创建逻辑
   - `reconcileShutdownTime()` - 定时删除逻辑
   - Server-Side Apply (SSA) 的使用
   - Condition 管理

### 第三阶段：理解测试与示例 (20-30 分钟)

6. **`test/e2e/basic_test.go`** - 基础功能 E2E 测试，展示完整使用流程
7. **`test/e2e/framework/`** - 测试框架工具，了解如何编写测试
8. **`examples/python-runtime-sandbox/`** - 实际使用示例

### 第四阶段：深入扩展功能 (可选，30-60 分钟)

9. **`extensions/api/v1alpha1/sandboxtemplate_types.go`** - SandboxTemplate CRD
10. **`extensions/api/v1alpha1/sandboxclaim_types.go`** - SandboxClaim CRD
11. **`extensions/api/v1alpha1/sandboxwarmpool_types.go`** - SandboxWarmPool CRD
12. **`extensions/controllers/sandboxclaim_controller.go`** - Claim 控制器逻辑
13. **`extensions/controllers/sandboxwarmpool_controller.go`** - WarmPool 控制器逻辑

### 第五阶段：理解发布与部署 (可选，10-20 分钟)

14. **`Makefile`** - 构建流程
15. **`.goreleaser.yaml`** - 发布配置
16. **`dev/tools/`** - 开发工具脚本
17. **`k8s/crds/`** - 生成的 CRD YAML

### 关键设计模式速查

| 模式 | 文件位置 | 说明 |
|------|----------|------|
| **FNV-1a 名称哈希** | `api/v1alpha1/sandbox_types.go` 的 `NameHash()` | 避免标签名长度限制 |
| **Server-Side Apply** | `controllers/sandbox_controller.go` 的 `sandboxControllerFieldOwner` | 字段所有权管理 |
| **Condition 管理** | `controllers/sandbox_controller.go` 的状态更新逻辑 | 标准 K8s Condition 模式 |
| **定时协调** | `controllers/sandbox_controller.go` 的 `reconcileShutdownTime()` | 使用 `ctrl.Result{RequeueAfter}` |
| **Hibernation 模式** | `spec.replicas=0` 的处理逻辑 | 删除 Pod 但保留 PVC |

---

## 快速上手命令示例

```bash
# 1. 克隆项目
git clone https://github.com/kubernetes-sigs/agent-sandbox.git
cd agent-sandbox

# 2. 本地开发环境一键启动
make deploy-kind

# 3. 应用一个示例 Sandbox
export KUBECONFIG=bin/KUBECONFIG
kubectl apply -f examples/python-runtime-sandbox/sandbox.yaml

# 4. 查看 Sandbox 状态
kubectl get sandboxes
kubectl describe sandbox python-runtime

# 5. 运行测试
make test-unit
make test-e2e

# 6. 清理环境
make delete-kind
```

---

## 相关文档

- **02-entrypoint.md** - 程序入口与启动流程（entry functions, CLI commands, initialization）
- **03-callchains.md** - 核心调用链（function call tree, key logic, sequence diagrams）
- **04-modules.md** - 模块依赖与数据流（module relationships, data structures, APIs）
- **05-architecture.md** - 系统架构（overall structure, flows, external systems）

---

**生成时间**: 2025-11-17
**基于版本**: Git commit `02a93c8 add CLAUDE.md`
