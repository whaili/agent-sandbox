# 02-entrypoint.md - 程序入口与启动流程

本文档详细描述 agent-sandbox 项目的程序入口点、命令行接口以及完整的启动流程。

## 1. 程序入口点

### 1.1 主控制器入口

**文件**: `cmd/agent-sandbox-controller/main.go`
**入口函数**: `func main()` (line 40)

这是 agent-sandbox 项目的核心入口点，负责启动 Kubernetes 控制器。

**主要职责**:
- 解析命令行标志参数
- 初始化日志系统
- 创建并配置 controller-runtime Manager
- 注册核心和扩展控制器
- 配置健康检查端点
- 启动控制器管理器

### 1.2 示例应用入口

**文件**: `examples/chrome-sandbox/cmd/chrome-sandbox-entrypoint/main.go`
**入口函数**: `func main()` (line 31)

这是 Chrome 沙盒示例的入口点，用于演示如何在 Sandbox 中运行浏览器。

**主要职责**:
- 启动 VNC 服务器（通过 Xtigervnc）
- 启动 Chrome 浏览器进程
- 等待服务就绪并协调多个进程生命周期

**注意**: 这是一个应用示例，不是 agent-sandbox 的核心组件。

---

## 2. 命令行接口 (CLI)

agent-sandbox 使用 Go 标准库 `flag` 包处理命令行参数，没有使用复杂的 CLI 框架（如 cobra）。

### 2.1 可用命令行标志

在 `cmd/agent-sandbox-controller/main.go:40-55` 中定义：

| 标志名称 | 类型 | 默认值 | 说明 |
|---------|------|--------|------|
| `--metrics-bind-address` | string | `:8080` | Prometheus 指标服务绑定地址 |
| `--health-probe-bind-address` | string | `:8081` | 健康检查和就绪检查端点地址 |
| `--leader-elect` | bool | `false` | 启用 Leader 选举（多副本部署时使用） |
| `--extensions` | bool | `false` | 启用扩展控制器（SandboxTemplate、SandboxClaim、SandboxWarmPool） |

### 2.2 日志配置标志

通过 `sigs.k8s.io/controller-runtime/pkg/log/zap` 包提供，使用 `opts.BindFlags(flag.CommandLine)` 绑定 (line 54)：

- `--zap-devel`: 启用开发模式日志
- `--zap-encoder`: 日志编码器（json/console）
- `--zap-log-level`: 日志级别
- `--zap-stacktrace-level`: 堆栈跟踪级别
- `--zap-time-encoding`: 时间编码格式

### 2.3 示例用法

```bash
# 基础启动（仅核心 Sandbox 控制器）
./bin/manager

# 启用扩展功能
./bin/manager --extensions

# 多副本部署（启用 Leader 选举）
./bin/manager --leader-elect --extensions

# 自定义端口和日志
./bin/manager \
  --metrics-bind-address=:9090 \
  --health-probe-bind-address=:9091 \
  --zap-log-level=debug \
  --extensions
```

---

## 3. 服务框架识别

### 3.1 Kubernetes Controller Runtime 框架

agent-sandbox 基于 **controller-runtime** (v0.22.2) 构建，这是 Kubernetes 官方的控制器开发框架。

**核心组件**:
- **Manager**: 管理控制器生命周期、客户端、缓存和 Webhook
- **Reconciler**: 实现协调循环逻辑
- **Scheme**: 管理 API 类型注册
- **Client**: 提供与 Kubernetes API 的交互

### 3.2 HTTP 服务端点

控制器自动提供以下 HTTP 端点：

| 端点路径 | 端口 | 功能 |
|---------|------|------|
| `/metrics` | 8080 | Prometheus 指标（由 controller-runtime 自动暴露） |
| `/healthz` | 8081 | 健康检查（存活探针） |
| `/readyz` | 8081 | 就绪检查 |

**实现位置**:
- `cmd/agent-sandbox-controller/main.go:102-109` - 健康检查注册
- `cmd/agent-sandbox-controller/main.go:64-73` - Manager 配置

---

## 4. 启动流程详解

### 4.1 启动流程概览

```mermaid
graph TD
    A[程序启动 main] --> B[解析命令行标志 flag.Parse]
    B --> C[初始化日志 ctrl.SetLogger]
    C --> D{是否启用扩展?}
    D -->|是| E[注册扩展 API Scheme]
    D -->|否| F[使用核心 Scheme]
    E --> G[创建 Manager ctrl.NewManager]
    F --> G
    G --> H[注册核心控制器 SandboxReconciler]
    H --> I{是否启用扩展?}
    I -->|是| J[注册 SandboxClaimReconciler]
    I -->|否| M[配置健康检查]
    J --> K[注册 SandboxWarmPoolReconciler]
    K --> M
    M --> N[启动 Manager mgr.Start]
    N --> O[控制器运行中]
    O --> P[监听系统信号 SIGTERM/SIGINT]
    P --> Q[优雅关闭]
```

### 4.2 详细启动步骤

#### 第一阶段: 配置加载 (lines 41-55)

```go
// 1. 定义命令行参数变量
var metricsAddr string
var enableLeaderElection bool
var probeAddr string
var extensions bool

// 2. 注册标志
flag.StringVar(&metricsAddr, "metrics-bind-address", ":8080", "...")
flag.StringVar(&probeAddr, "health-probe-bind-address", ":8081", "...")
flag.BoolVar(&enableLeaderElection, "leader-elect", false, "...")
flag.BoolVar(&extensions, "extensions", false, "...")

// 3. 绑定 zap 日志标志
opts := zap.Options{Development: true}
opts.BindFlags(flag.CommandLine)

// 4. 解析命令行
flag.Parse()
```

#### 第二阶段: 依赖初始化 (lines 57-63)

```go
// 1. 设置全局日志器
ctrl.SetLogger(zap.New(zap.UseFlagOptions(&opts)))

// 2. 获取基础 Scheme (已包含 Sandbox API)
scheme := controllers.Scheme  // 在 controllers/sandbox_controller.go:51-57 中初始化

// 3. 如果启用扩展，添加扩展 API 类型
if extensions {
    utilruntime.Must(extensionsv1alpha1.AddToScheme(scheme))
}
```

**Scheme 初始化** (在 `controllers/sandbox_controller.go:54-57`):
```go
func init() {
    utilruntime.Must(clientgoscheme.AddToScheme(Scheme))  // 添加 core/v1 等
    utilruntime.Must(sandboxv1alpha1.AddToScheme(Scheme)) // 添加 Sandbox API
}
```

#### 第三阶段: Manager 创建 (lines 64-73)

```go
mgr, err := ctrl.NewManager(ctrl.GetConfigOrDie(), ctrl.Options{
    Scheme:                 scheme,
    HealthProbeBindAddress: probeAddr,
    LeaderElection:         enableLeaderElection,
    LeaderElectionID:       "a3317529.x-k8s.io",
})
```

**Manager 功能**:
- 创建 Kubernetes 客户端和缓存
- 启动 SharedInformer（监听 API 对象变化）
- 管理 Leader 选举（如果启用）
- 暴露 HTTP 服务端点

#### 第四阶段: 控制器注册 (lines 75-98)

**4.1 注册核心控制器** (lines 75-81)

```go
if err = (&controllers.SandboxReconciler{
    Client: mgr.GetClient(),
    Scheme: mgr.GetScheme(),
}).SetupWithManager(mgr); err != nil {
    setupLog.Error(err, "unable to create controller", "controller", "Sandbox")
    os.Exit(1)
}
```

在 `controllers/sandbox_controller.go:529-547` 中的 `SetupWithManager`:
```go
func (r *SandboxReconciler) SetupWithManager(mgr ctrl.Manager) error {
    labelSelectorPredicate, _ := predicate.LabelSelectorPredicate(...)
    return ctrl.NewControllerManagedBy(mgr).
        For(&sandboxv1alpha1.Sandbox{}).              // 监听 Sandbox 对象
        Watches(&corev1.Pod{}, ...).                  // 监听带标签的 Pod
        Watches(&corev1.Service{}, ...).              // 监听带标签的 Service
        Complete(r)
}
```

**4.2 注册扩展控制器** (lines 83-98, 仅当 `--extensions` 启用)

```go
// SandboxClaim 控制器
if err = (&extensionscontrollers.SandboxClaimReconciler{
    Client: mgr.GetClient(),
    Scheme: mgr.GetScheme(),
}).SetupWithManager(mgr); err != nil {
    // ...
}

// SandboxWarmPool 控制器
if err = (&extensionscontrollers.SandboxWarmPoolReconciler{
    Client: mgr.GetClient(),
}).SetupWithManager(mgr); err != nil {
    // ...
}
```

- **SandboxClaimReconciler** (`extensions/controllers/sandboxclaim_controller.go:336-341`):
  - 监听 `SandboxClaim` 对象
  - 拥有 `Sandbox` 对象（通过 OwnerReference）

- **SandboxWarmPoolReconciler** (`extensions/controllers/sandboxwarmpool_controller.go:294-299`):
  - 监听 `SandboxWarmPool` 对象
  - 拥有 `Pod` 对象

#### 第五阶段: 健康检查配置 (lines 102-109)

```go
// 添加存活探针
if err := mgr.AddHealthzCheck("healthz", healthz.Ping); err != nil {
    setupLog.Error(err, "unable to set up health check")
    os.Exit(1)
}

// 添加就绪探针
if err := mgr.AddReadyzCheck("readyz", healthz.Ping); err != nil {
    setupLog.Error(err, "unable to set up ready check")
    os.Exit(1)
}
```

#### 第六阶段: 启动服务 (lines 111-116)

```go
setupLog.Info("starting manager")

// 启动 Manager 并监听系统信号
if err := mgr.Start(ctrl.SetupSignalHandler()); err != nil {
    setupLog.Error(err, "problem running manager")
    os.Exit(1)
}
```

**`mgr.Start()` 内部行为**:
1. 启动缓存同步（等待 Informer 初始化）
2. 启动健康检查 HTTP 服务器
3. 启动指标 HTTP 服务器
4. 如果启用，执行 Leader 选举
5. 启动所有已注册的控制器
6. 启动协调循环（Reconciliation Loop）
7. 阻塞直到收到信号 (SIGTERM/SIGINT)

**信号处理** (`ctrl.SetupSignalHandler()`):
- 捕获 `SIGTERM` 和 `SIGINT`
- 触发优雅关闭流程
- 等待正在进行的协调操作完成

---

## 5. 启动顺序时序图

```mermaid
sequenceDiagram
    participant Main as main()
    participant Flag as flag包
    participant Logger as 日志系统
    participant Scheme as API Scheme
    participant Mgr as Manager
    participant SandboxCtrl as SandboxReconciler
    participant ExtCtrl as 扩展控制器
    participant HTTP as HTTP服务器
    participant K8s as Kubernetes API

    Main->>Flag: 1. flag.Parse() 解析参数
    Main->>Logger: 2. ctrl.SetLogger() 初始化日志
    Main->>Scheme: 3. 获取基础 Scheme
    alt 启用扩展
        Main->>Scheme: 4. 添加扩展 API 类型
    end

    Main->>Mgr: 5. ctrl.NewManager() 创建管理器
    Mgr->>K8s: 6. 连接 Kubernetes API
    Mgr->>Mgr: 7. 初始化客户端和缓存

    Main->>SandboxCtrl: 8. 创建 SandboxReconciler
    SandboxCtrl->>Mgr: 9. SetupWithManager() 注册监听
    Mgr->>Mgr: 10. 配置 Sandbox/Pod/Service 监听器

    alt 启用扩展
        Main->>ExtCtrl: 11. 创建 SandboxClaimReconciler
        ExtCtrl->>Mgr: 12. SetupWithManager() 注册监听
        Main->>ExtCtrl: 13. 创建 SandboxWarmPoolReconciler
        ExtCtrl->>Mgr: 14. SetupWithManager() 注册监听
    end

    Main->>HTTP: 15. AddHealthzCheck() 配置健康检查
    Main->>HTTP: 16. AddReadyzCheck() 配置就绪检查

    Main->>Mgr: 17. mgr.Start() 启动管理器
    Mgr->>K8s: 18. 启动缓存同步
    K8s-->>Mgr: 19. 返回缓存数据
    Mgr->>HTTP: 20. 启动 HTTP 服务器 (8080/8081)
    Mgr->>SandboxCtrl: 21. 启动控制器协调循环
    alt 启用扩展
        Mgr->>ExtCtrl: 22. 启动扩展控制器循环
    end

    Note over Mgr: 控制器运行中，持续监听资源变化

    Mgr->>Main: 23. 接收到 SIGTERM/SIGINT
    Main->>Mgr: 24. 优雅关闭所有组件
```

---

## 6. 控制器协调循环启动

### 6.1 SandboxReconciler 启动流程

当 Manager 启动后，`SandboxReconciler` 的 `Reconcile()` 方法会在以下情况被触发：

1. **Sandbox 资源变化**:
   - 创建新的 Sandbox
   - 更新现有 Sandbox 的 Spec 或 Metadata
   - Sandbox 标记为删除

2. **子资源变化** (通过 Watches 配置):
   - 带有 `agents.x-k8s.io/sandbox-name-hash` 标签的 Pod 变化
   - 带有 `agents.x-k8s.io/sandbox-name-hash` 标签的 Service 变化

**协调入口**: `controllers/sandbox_controller.go:80`
```go
func (r *SandboxReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error)
```

### 6.2 扩展控制器启动流程

**SandboxClaimReconciler** (`extensions/controllers/sandboxclaim_controller.go:57`):
- 监听 `SandboxClaim` 创建/更新
- 根据 `SandboxTemplate` 创建 `Sandbox`
- 更新 Claim 状态

**SandboxWarmPoolReconciler** (`extensions/controllers/sandboxwarmpool_controller.go`):
- 监听 `SandboxWarmPool` 配置
- 维护预热的 Sandbox 池
- 管理池中 Pod 的生命周期

---

## 7. 关键初始化依赖

### 7.1 外部依赖

| 依赖项 | 用途 | 初始化位置 |
|--------|------|-----------|
| Kubernetes API Server | 资源协调目标 | `ctrl.GetConfigOrDie()` (line 64) |
| Kubernetes Auth Plugins | 认证插件（Azure/GCP/OIDC） | `_ "k8s.io/client-go/plugin/pkg/client/auth"` (line 23) |

**配置来源优先级** (`ctrl.GetConfigOrDie()`):
1. `--kubeconfig` 标志
2. `KUBECONFIG` 环境变量
3. `~/.kube/config` 文件
4. In-Cluster 配置 (`/var/run/secrets/kubernetes.io/serviceaccount/`)

### 7.2 内部依赖

- **Scheme 注册** (在 `init()` 函数中，优先于 `main()` 执行):
  - `clientgoscheme.AddToScheme()`: 注册 core/v1 等标准类型
  - `sandboxv1alpha1.AddToScheme()`: 注册 Sandbox CRD
  - `extensionsv1alpha1.AddToScheme()`: 注册扩展 CRD（如果启用）

---

## 8. 启动故障处理

### 8.1 错误退出点

程序在以下情况会立即退出 (`os.Exit(1)`):

| 退出位置 | 错误场景 | 日志关键字 |
|---------|---------|-----------|
| Line 72 | 无法创建 Manager | `unable to start manager` |
| Line 80 | 无法创建 Sandbox 控制器 | `unable to create controller: Sandbox` |
| Line 89 | 无法创建 SandboxClaim 控制器 | `unable to create controller: SandboxClaim` |
| Line 96 | 无法创建 SandboxWarmPool 控制器 | `unable to create controller: SandboxWarmPool` |
| Line 104 | 无法设置健康检查 | `unable to set up health check` |
| Line 108 | 无法设置就绪检查 | `unable to set up ready check` |
| Line 114 | Manager 运行失败 | `problem running manager` |

### 8.2 常见启动失败原因

1. **无法连接 Kubernetes API**:
   ```
   unable to start manager: unable to get config
   ```
   - 检查 `KUBECONFIG` 或 `~/.kube/config`
   - 验证集群连接性

2. **端口绑定冲突**:
   ```
   unable to start manager: bind: address already in use
   ```
   - 修改 `--metrics-bind-address` 或 `--health-probe-bind-address`

3. **权限不足**:
   ```
   unable to create controller: cannot list resource "sandboxes"
   ```
   - 检查 ServiceAccount RBAC 权限
   - 确认 CRD 已安装

---

## 9. 启动验证

### 9.1 检查控制器是否正常启动

**查看日志**:
```bash
kubectl logs -n agent-sandbox-system deployment/agent-sandbox-controller-manager
```

**预期日志输出**:
```
INFO    setup   starting manager
INFO    controller-runtime.metrics      Metrics server is starting to listen    {"addr": ":8080"}
INFO    Starting server {"path": "/metrics", "kind": "metrics", "addr": ":8080"}
INFO    Starting server {"path": "/healthz", "kind": "health probe", "addr": ":8081"}
INFO    controller-runtime.manager      Starting EventSource    {"controller": "sandbox", "source": "kind source: *v1alpha1.Sandbox"}
INFO    controller-runtime.manager      Starting Controller     {"controller": "sandbox"}
INFO    controller-runtime.manager.control-plane.controller    Starting workers        {"controller": "sandbox", "worker count": 1}
```

### 9.2 健康检查

```bash
# 存活检查
curl http://localhost:8081/healthz
# 预期: ok

# 就绪检查
curl http://localhost:8081/readyz
# 预期: ok

# Prometheus 指标
curl http://localhost:8080/metrics
```

### 9.3 验证扩展功能

如果使用 `--extensions` 启动，应看到额外的日志：
```
INFO    controller-runtime.manager      Starting EventSource    {"controller": "sandboxclaim", ...}
INFO    controller-runtime.manager      Starting EventSource    {"controller": "sandboxwarmpool", ...}
```

---

## 10. 总结

### 10.1 启动流程关键点

1. **简洁的入口设计**: 使用标准 `flag` 包，没有复杂的子命令结构
2. **模块化初始化**: Scheme → Manager → Controllers → HealthChecks 顺序清晰
3. **可选扩展架构**: 通过 `--extensions` 标志控制扩展功能加载
4. **优雅关闭**: 信号处理确保正在进行的协调操作完成
5. **快速失败**: 任何初始化错误立即退出，避免部分失败状态

### 10.2 启动时间估算

在典型 Kubernetes 集群中：
- **缓存同步**: ~2-5 秒（取决于集群中资源数量）
- **Controller 启动**: ~1 秒
- **健康检查就绪**: ~100 毫秒
- **总启动时间**: ~3-7 秒

### 10.3 下一步阅读

- **03-callchains.md**: 深入了解控制器协调循环的核心调用链
- **04-modules.md**: 了解模块间的数据流和依赖关系
- **05-architecture.md**: 掌握整体系统架构和设计理念
