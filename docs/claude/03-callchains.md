# 03-callchains.md - 核心调用链

## 目录

- [1. 程序启动调用链](#1-程序启动调用链)
- [2. Sandbox 核心协调循环](#2-sandbox-核心协调循环)
- [3. Extensions 调用链](#3-extensions-调用链)
- [4. 主要时序图](#4-主要时序图)

---

## 1. 程序启动调用链

### 1.1 入口函数调用树

```
main()                                                  // cmd/agent-sandbox-controller/main.go:40
├── flag.Parse()                                        // 解析命令行参数 (metricsAddr, probeAddr, enableLeaderElection, extensions)
├── ctrl.SetLogger()                                    // 设置日志记录器
├── ctrl.NewManager()                                   // 创建 Controller Manager
│   └── ctrl.GetConfigOrDie()                           // 获取 Kubernetes 配置或退出
├── (&SandboxReconciler{}).SetupWithManager()          // controllers/sandbox_controller.go:529
│   └── ctrl.NewControllerManagedBy()                   // 配置 Sandbox 控制器
│       ├── For(&sandboxv1alpha1.Sandbox{})             // 监听 Sandbox 资源
│       ├── Watches(&corev1.Pod{})                      // 监听带特定标签的 Pod
│       └── Watches(&corev1.Service{})                  // 监听带特定标签的 Service
├── [可选] (&SandboxClaimReconciler{}).SetupWithManager()    // extensions/controllers/sandboxclaim_controller.go:336
│   └── ctrl.NewControllerManagedBy()
│       ├── For(&SandboxClaim{})                        // 监听 SandboxClaim 资源
│       └── Owns(&Sandbox{})                            // 监听其拥有的 Sandbox 资源
├── [可选] (&SandboxWarmPoolReconciler{}).SetupWithManager() // extensions/controllers/sandboxwarmpool_controller.go:294
│   └── ctrl.NewControllerManagedBy()
│       ├── For(&SandboxWarmPool{})                     // 监听 SandboxWarmPool 资源
│       └── Owns(&corev1.Pod{})                         // 监听其拥有的 Pod
├── mgr.AddHealthzCheck()                               // 添加健康检查端点 /healthz
├── mgr.AddReadyzCheck()                                // 添加就绪检查端点 /readyz
└── mgr.Start()                                         // 启动 Manager (阻塞直到收到停止信号)
    └── ctrl.SetupSignalHandler()                       // 设置信号处理器 (SIGTERM, SIGINT)
```

**关键分支：**
- **🔀 extensions 分支**: 当 `--extensions` 标志为 `true` 时，额外注册 `SandboxClaim` 和 `SandboxWarmPool` 控制器
- **❌ 错误处理**: 每个 Setup 步骤失败时调用 `os.Exit(1)` 终止程序

---

## 2. Sandbox 核心协调循环

### 2.1 Reconcile 主调用树

```
SandboxReconciler.Reconcile()                           // controllers/sandbox_controller.go:81
├── r.Get(sandbox)                                      // 获取 Sandbox 资源
│   └── [分支] IsNotFound() → return nil                // 资源已删除，忽略
├── [条件] DeletionTimestamp 非零 → return              // Sandbox 正在被删除，直接返回
├── [初始化] spec.Replicas = 1 (如果为 nil)             // 默认副本数为 1
├── checkSandboxExpiry()                                // controllers/sandbox_controller.go:507
│   ├── [检查] spec.ShutdownTime 是否存在
│   ├── [检查] 当前时间是否超过 ShutdownTime
│   └── [返回] (expired bool, requeueAfter time.Duration)
├── [分支 1: 已过期] r.handleSandboxExpiry()            // controllers/sandbox_controller.go:467
│   ├── r.Delete(pod)                                   // 删除 Pod
│   ├── r.Delete(service)                               // 删除 Service
│   └── meta.SetStatusCondition(Ready=False, Reason="SandboxExpired")
└── [分支 2: 未过期] r.reconcileChildResources()        // controllers/sandbox_controller.go:126
    ├── NameHash(sandbox.Name)                          // controllers/sandbox_controller.go:236
    │   └── fnv.New32a().Sum32() → hex string           // 生成 FNV-1a 哈希值
    ├── r.reconcilePVCs()                               // controllers/sandbox_controller.go:435
    │   └── for each volumeClaimTemplate:
    │       ├── r.Get(pvc)                              // 检查 PVC 是否存在
    │       └── [如果不存在] r.Create(pvc)               // 创建 PVC
    ├── r.reconcilePod()                                // controllers/sandbox_controller.go:293
    │   ├── r.List(podList, labelSelector)              // 列出所有匹配标签的 Pod
    │   ├── r.Get(pod)                                  // 根据名称获取 Pod
    │   ├── [条件 1: replicas==0]                       // 休眠模式
    │   │   ├── r.Delete(pod)                           // 删除 Pod
    │   │   ├── r.Patch(sandbox)                        // 移除 Pod 名称注解
    │   │   └── return nil
    │   ├── [条件 2: Pod 存在]                          // 更新现有 Pod
    │   │   ├── 设置 labels[sandboxLabel]
    │   │   ├── ctrl.SetControllerReference()           // 设置控制器引用
    │   │   └── r.Update(pod)
    │   └── [条件 3: Pod 不存在]                        // 创建新 Pod
    │       ├── 合并 PodTemplate 的 labels/annotations
    │       ├── 从 volumeClaimTemplates 生成 volumes
    │       ├── ctrl.SetControllerReference()
    │       └── r.Create(pod)
    ├── r.reconcileService()                            // controllers/sandbox_controller.go:246
    │   ├── r.Get(service)                              // 检查 Service 是否存在
    │   └── [如果不存在] r.Create(service)               // 创建 Headless Service
    │       ├── ClusterIP: "None"                       // Headless Service
    │       ├── Selector: sandboxLabel=nameHash
    │       └── 更新 status.ServiceFQDN
    ├── r.computeReadyCondition()                       // controllers/sandbox_controller.go:158
    │   ├── [检查] err != nil → Reason="ReconcilerError"
    │   ├── [检查] Pod.Status.Phase == Running && PodReady
    │   ├── [检查] replicas==0 → podReady = true
    │   └── [检查] Service != nil → svcReady = true
    └── r.updateStatus()                                // controllers/sandbox_controller.go:218
        ├── [检查] DeepEqual(oldStatus, newStatus)
        └── [如果有变化] r.Status().Update()
```

**关键分支：**
- **🔀 过期检查**: 根据 `spec.shutdownTime` 判断是否执行删除操作
- **🔀 副本数控制**: `replicas=0` 触发休眠模式（删除 Pod 但保留 PVC）
- **🔀 Pod 存在性**: 根据 Pod 是否存在决定执行创建或更新
- **❌ 错误聚合**: 使用 `errors.Join()` 聚合所有子资源协调过程中的错误
- **🔄 重新排队**: 如果设置了 `shutdownTime`，计算下次协调时间

---

## 3. Extensions 调用链

### 3.1 SandboxClaim 调用树

```
SandboxClaimReconciler.Reconcile()                      // extensions/controllers/sandboxclaim_controller.go:58
├── r.Get(claim)                                        // 获取 SandboxClaim 资源
│   └── [分支] IsNotFound() → return nil
├── [条件] DeletionTimestamp 非零 → return
├── r.getTemplate()                                     // extensions/controllers/sandboxclaim_controller.go:318
│   └── r.Get(template)                                 // 获取 SandboxTemplate
│       └── [如果不存在] return ErrTemplateNotFound
├── r.getOrCreateSandbox()                              // extensions/controllers/sandboxclaim_controller.go:289
│   ├── r.Get(sandbox)                                  // 检查 Sandbox 是否已存在
│   ├── [如果存在] r.isControlledByClaim()              // extensions/controllers/sandboxclaim_controller.go:161
│   │   └── 检查 OwnerReference.UID 是否匹配
│   └── [如果不存在] r.createSandbox()                  // extensions/controllers/sandboxclaim_controller.go:242
│       ├── controllerutil.SetControllerReference()     // 设置 Claim 为控制器
│       ├── r.tryAdoptPodFromPool()                     // extensions/controllers/sandboxclaim_controller.go:172
│       │   ├── r.List(podList, labelSelector)          // 列出 WarmPool 中的 Pod
│       │   ├── 过滤：排除被删除的和有其他控制器的 Pod
│       │   ├── sort.Slice() 按创建时间排序              // 优先使用最旧的 Pod
│       │   ├── 移除 poolLabel 和 sandboxTemplateRefHash
│       │   ├── pod.OwnerReferences = nil               // 清空所有者引用
│       │   └── r.Update(pod)
│       ├── [如果有 adoptedPod] 设置 annotations[SanboxPodNameAnnotation]
│       └── r.Create(sandbox)                           // 创建 Sandbox
├── r.computeAndSetStatus()                             // extensions/controllers/sandboxclaim_controller.go:151
│   ├── r.computeReadyCondition()                       // extensions/controllers/sandboxclaim_controller.go:115
│   │   ├── [检查] err == ErrTemplateNotFound → Reason="TemplateNotFound"
│   │   ├── [检查] err != nil → Reason="ReconcilerError"
│   │   └── [检查] sandbox.Status.Conditions[Ready] == True
│   └── meta.SetStatusCondition()
└── r.updateStatus()                                    // extensions/controllers/sandboxclaim_controller.go:93
    └── r.Status().Update()
```

**关键分支：**
- **🔀 模板查找**: 如果 SandboxTemplate 不存在，设置 `TemplateNotFound` 状态
- **🔀 Sandbox 存在性**: 如果 Sandbox 已存在，验证其归属；否则创建新的
- **🚀 WarmPool 优化**: 尝试从 WarmPool 中领养预热的 Pod，加速启动
- **❌ 控制器冲突**: 如果 Sandbox 已存在但不属于当前 Claim，返回错误

### 3.2 SandboxWarmPool 调用树

```
SandboxWarmPoolReconciler.Reconcile()                   // extensions/controllers/sandboxwarmpool_controller.go:53
├── r.Get(warmPool)                                     // 获取 SandboxWarmPool 资源
│   └── [分支] IsNotFound() → return nil
├── [条件] DeletionTimestamp 非零 → return
├── r.reconcilePool()                                   // extensions/controllers/sandboxwarmpool_controller.go:91
│   ├── NameHash(warmPool.Name) → poolNameHash
│   ├── r.List(podList, labelSelector)                  // 列出所有带 poolLabel 的 Pod
│   ├── for each pod in podList:
│   │   ├── [跳过] DeletionTimestamp 非零
│   │   ├── controllerRef := GetControllerOf(pod)
│   │   ├── [条件 1] controllerRef == nil
│   │   │   └── r.adoptPod()                            // extensions/controllers/sandboxwarmpool_controller.go:195
│   │   │       ├── SetControllerReference()
│   │   │       └── r.Update(pod)
│   │   ├── [条件 2] controllerRef.UID == warmPool.UID
│   │   │   └── activePods.append(pod)                  // 归属此 WarmPool
│   │   └── [条件 3] 其他控制器 → 忽略
│   ├── 计算 currentReplicas = len(activePods)
│   ├── [分支 1: 需要创建] currentReplicas < desiredReplicas
│   │   └── for i := 0; i < podsToCreate; i++:
│   │       └── r.createPoolPod()                       // extensions/controllers/sandboxwarmpool_controller.go:203
│   │           ├── r.getTemplate()                     // extensions/controllers/sandboxwarmpool_controller.go:276
│   │           │   └── r.Get(template)
│   │           ├── 合并 labels (poolLabel, sandboxTemplateRefHash, template labels)
│   │           ├── 合并 annotations
│   │           ├── SetControllerReference()
│   │           └── r.Create(pod)
│   └── [分支 2: 需要删除] currentReplicas > desiredReplicas
│       ├── sort.Slice() 按创建时间排序（最新的优先）
│       └── for i := 0; i < podsToDelete; i++:
│           └── r.Delete(pod)                           // 删除最新的 Pod
└── r.updateStatus()                                    // extensions/controllers/sandboxwarmpool_controller.go:259
    └── r.Status().Update()
```

**关键分支：**
- **🔀 Pod 所有权**: 根据 ControllerReference 判断 Pod 归属，必要时领养孤立 Pod
- **🔀 副本数调整**: 根据 `spec.replicas` 动态创建或删除 Pod
- **🔄 优先级策略**: 删除时优先删除最新的 Pod，保留旧的预热 Pod
- **❌ 错误聚合**: 使用 `errors.Join()` 聚合批量操作中的错误

---

## 4. 主要时序图

### 4.1 Sandbox 完整生命周期

```mermaid
sequenceDiagram
    participant User as 用户/客户端
    participant API as Kubernetes API Server
    participant Ctrl as SandboxReconciler
    participant K8s as Kubernetes 子系统

    User->>API: 创建 Sandbox 资源
    API->>Ctrl: 触发 Reconcile(sandbox)

    rect rgb(240, 248, 255)
        Note over Ctrl: 1. 初始化与验证
        Ctrl->>API: Get(sandbox)
        API-->>Ctrl: sandbox 对象
        Ctrl->>Ctrl: checkSandboxExpiry()
        alt Sandbox 已过期
            Ctrl->>K8s: Delete(pod)
            Ctrl->>K8s: Delete(service)
            Ctrl->>API: UpdateStatus(Ready=False, Reason=Expired)
            Ctrl-->>API: Reconcile 完成
        end
    end

    rect rgb(255, 250, 240)
        Note over Ctrl: 2. 协调子资源
        Ctrl->>Ctrl: NameHash(sandbox.Name)

        Note over Ctrl: 2.1 协调 PVC
        loop 每个 volumeClaimTemplate
            Ctrl->>API: Get(pvc)
            alt PVC 不存在
                Ctrl->>K8s: Create(pvc)
            end
        end

        Note over Ctrl: 2.2 协调 Pod
        Ctrl->>API: List(pods, labelSelector)
        Ctrl->>API: Get(pod, sandbox.Name)
        alt replicas == 0 (休眠模式)
            Ctrl->>K8s: Delete(pod)
            Ctrl->>API: Patch(sandbox, 移除 Pod 注解)
        else Pod 不存在 且 replicas == 1
            Ctrl->>Ctrl: 构建 Pod Spec (合并 labels, volumes)
            Ctrl->>K8s: Create(pod)
        else Pod 存在
            Ctrl->>K8s: Update(pod, 设置标签和控制器引用)
        end

        Note over Ctrl: 2.3 协调 Service
        Ctrl->>API: Get(service)
        alt Service 不存在
            Ctrl->>K8s: Create(service, ClusterIP=None)
            Ctrl->>Ctrl: 设置 status.ServiceFQDN
        end
    end

    rect rgb(240, 255, 240)
        Note over Ctrl: 3. 计算状态
        Ctrl->>Ctrl: computeReadyCondition(pod, service)
        alt Pod Ready && Service 存在
            Ctrl->>API: UpdateStatus(Ready=True)
        else
            Ctrl->>API: UpdateStatus(Ready=False)
        end
    end

    Ctrl-->>API: Reconcile 完成 (RequeueAfter)
```

### 4.2 SandboxClaim 与 WarmPool 协作

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as API Server
    participant WarmPool as WarmPoolReconciler
    participant Claim as ClaimReconciler
    participant Sandbox as SandboxReconciler
    participant K8s as Kubernetes

    Note over User,K8s: 阶段 1: 创建 WarmPool 并预热 Pod
    User->>API: 创建 SandboxWarmPool (replicas=5)
    API->>WarmPool: Reconcile(warmPool)
    WarmPool->>API: Get(SandboxTemplate)
    API-->>WarmPool: template spec
    loop 创建 5 个 Pod
        WarmPool->>K8s: Create(pod)
        Note over WarmPool,K8s: labels: poolLabel, sandboxTemplateRefHash
    end
    WarmPool->>API: UpdateStatus(replicas=5)

    Note over User,K8s: 阶段 2: 用户请求 Sandbox
    User->>API: 创建 SandboxClaim
    API->>Claim: Reconcile(claim)
    Claim->>API: Get(SandboxTemplate)
    API-->>Claim: template
    Claim->>API: Get(Sandbox)
    API-->>Claim: NotFound

    rect rgb(255, 250, 205)
        Note over Claim,K8s: 快速分配：从 WarmPool 领养 Pod
        Claim->>API: List(pods, templateRefHash)
        API-->>Claim: WarmPool 中的 Pod 列表
        Claim->>Claim: 过滤并排序 (最旧优先)
        Claim->>K8s: Update(pod, 移除 pool labels, 清空 OwnerRef)
        Claim->>API: Create(Sandbox, annotation=adoptedPodName)
    end

    API->>Sandbox: Reconcile(sandbox)
    Sandbox->>API: Get(pod, adoptedPodName)
    Sandbox->>K8s: Update(pod, 设置 Sandbox OwnerRef)
    Sandbox->>K8s: Create(service)
    Sandbox->>API: UpdateStatus(Ready=True)

    Claim->>API: UpdateStatus(Ready=True, sandboxName)
    Claim-->>User: Sandbox 已就绪 (使用预热 Pod)

    Note over WarmPool: 阶段 3: WarmPool 回填
    API->>WarmPool: Reconcile(warmPool) (检测到副本数 < 5)
    WarmPool->>K8s: Create(pod) (补充新 Pod)
    WarmPool->>API: UpdateStatus(replicas=5)
```

### 4.3 Sandbox 休眠与唤醒

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as API Server
    participant Ctrl as SandboxReconciler
    participant K8s as Kubernetes

    Note over User,K8s: 初始状态: Sandbox Running (replicas=1)
    rect rgb(255, 240, 240)
        Note over User: 休眠操作
        User->>API: Patch(sandbox, spec.replicas=0)
        API->>Ctrl: Reconcile(sandbox)
        Ctrl->>API: Get(sandbox)
        Ctrl->>Ctrl: 检查 spec.replicas == 0
        Ctrl->>API: Get(pod)
        Ctrl->>K8s: Delete(pod)
        Note over Ctrl: PVC 保留不删除
        Ctrl->>API: Patch(sandbox, 移除 Pod 注解)
        Ctrl->>API: UpdateStatus(replicas=0, Ready=True)
        Note over Ctrl: Ready=True 因为 replicas=0 是预期状态
    end

    rect rgb(240, 255, 240)
        Note over User: 唤醒操作
        User->>API: Patch(sandbox, spec.replicas=1)
        API->>Ctrl: Reconcile(sandbox)
        Ctrl->>API: Get(sandbox)
        Ctrl->>Ctrl: 检查 spec.replicas == 1
        Ctrl->>API: Get(pod)
        API-->>Ctrl: NotFound
        Ctrl->>Ctrl: 构建 Pod Spec (复用 PVC)
        Ctrl->>K8s: Create(pod)
        Note over K8s: Pod 挂载现有 PVC，恢复状态
        K8s-->>Ctrl: Pod Created
        Ctrl->>API: UpdateStatus(replicas=1, Ready=False)

        Note over K8s: Pod 启动并 Ready
        K8s->>API: Pod Status Update (Ready=True)
        API->>Ctrl: Reconcile(sandbox) (由于 Pod 变化触发)
        Ctrl->>Ctrl: computeReadyCondition()
        Ctrl->>API: UpdateStatus(Ready=True)
    end
```

### 4.4 Sandbox 定时删除

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as API Server
    participant Ctrl as SandboxReconciler
    participant K8s as Kubernetes
    participant Time as 时间

    User->>API: Create(sandbox, shutdownTime=T+10min)
    API->>Ctrl: Reconcile(sandbox)
    Ctrl->>Ctrl: checkSandboxExpiry()
    Note over Ctrl: 当前时间 < shutdownTime
    Ctrl->>Ctrl: requeueAfter = max(remainingTime, 2s)
    Ctrl-->>API: Reconcile 完成 (RequeueAfter=10min)

    Note over Time: 时间流逝...

    Time->>Ctrl: RequeueAfter 触发
    Ctrl->>Ctrl: checkSandboxExpiry()
    Note over Ctrl: 当前时间 >= shutdownTime
    Ctrl->>Ctrl: expired = true

    rect rgb(255, 235, 235)
        Note over Ctrl: 执行过期清理
        Ctrl->>K8s: Delete(pod)
        Ctrl->>K8s: Delete(service)
        Note over Ctrl: PVC 保留 (由 OwnerReference 决定)
        Ctrl->>API: UpdateStatus(Ready=False, Reason=Expired, replicas=0)
    end

    Ctrl-->>API: Reconcile 完成

    opt 用户可选操作
        User->>API: Delete(sandbox)
        Note over K8s: 级联删除所有子资源 (PVC, Pod, Service)
    end
```

---

## 5. 关键函数说明

### 5.1 核心协调函数

| 函数 | 文件路径 | 作用 |
|------|---------|------|
| `main()` | `cmd/agent-sandbox-controller/main.go:40` | 程序入口，初始化 Manager 并启动所有控制器 |
| `SandboxReconciler.Reconcile()` | `controllers/sandbox_controller.go:81` | Sandbox 主协调循环，协调 Pod/Service/PVC 并更新状态 |
| `SandboxReconciler.reconcileChildResources()` | `controllers/sandbox_controller.go:126` | 协调所有子资源 (PVC → Pod → Service) |
| `SandboxReconciler.reconcilePod()` | `controllers/sandbox_controller.go:293` | 协调 Pod：创建、更新或删除（支持休眠模式） |
| `SandboxReconciler.reconcileService()` | `controllers/sandbox_controller.go:246` | 协调 Headless Service，提供稳定 DNS 标识 |
| `SandboxReconciler.reconcilePVCs()` | `controllers/sandbox_controller.go:435` | 协调 PVC，确保持久化存储存在 |
| `SandboxReconciler.handleSandboxExpiry()` | `controllers/sandbox_controller.go:467` | 处理过期 Sandbox，删除 Pod 和 Service |
| `checkSandboxExpiry()` | `controllers/sandbox_controller.go:507` | 检查 Sandbox 是否超过 shutdownTime |
| `NameHash()` | `controllers/sandbox_controller.go:236` | 计算对象名称的 FNV-1a 哈希，用于标签值 |
| `computeReadyCondition()` | `controllers/sandbox_controller.go:158` | 计算 Sandbox 的 Ready Condition |

### 5.2 Extensions 函数

| 函数 | 文件路径 | 作用 |
|------|---------|------|
| `SandboxClaimReconciler.Reconcile()` | `extensions/controllers/sandboxclaim_controller.go:58` | SandboxClaim 主协调循环，从 Template 创建 Sandbox |
| `getOrCreateSandbox()` | `extensions/controllers/sandboxclaim_controller.go:289` | 获取或创建 Sandbox，确保幂等性 |
| `tryAdoptPodFromPool()` | `extensions/controllers/sandboxclaim_controller.go:172` | 从 WarmPool 中领养预热的 Pod，加速启动 |
| `SandboxWarmPoolReconciler.Reconcile()` | `extensions/controllers/sandboxwarmpool_controller.go:53` | WarmPool 主协调循环，维护预热 Pod 池 |
| `reconcilePool()` | `extensions/controllers/sandboxwarmpool_controller.go:91` | 调整 WarmPool 中的 Pod 数量（创建或删除） |
| `createPoolPod()` | `extensions/controllers/sandboxwarmpool_controller.go:203` | 创建预热 Pod，带 poolLabel 和 templateRefHash |
| `adoptPod()` | `extensions/controllers/sandboxwarmpool_controller.go:195` | 领养孤立的 Pod 到 WarmPool |

### 5.3 工具函数

| 函数 | 文件路径 | 作用 |
|------|---------|------|
| `ctrl.NewManager()` | `sigs.k8s.io/controller-runtime` | 创建 Controller Manager |
| `ctrl.SetControllerReference()` | `sigs.k8s.io/controller-runtime` | 设置子资源的 OwnerReference |
| `meta.SetStatusCondition()` | `k8s.io/apimachinery/pkg/api/meta` | 设置或更新资源的状态条件 |
| `errors.Join()` | `errors` (Go 1.20+) | 聚合多个错误 |
| `fnv.New32a()` | `hash/fnv` | 创建 FNV-1a 哈希生成器 |

---

## 6. 并发与错误处理机制

### 6.1 并发控制

- **Leader Election**: 通过 `--leader-elect` 标志启用，确保多实例部署时只有一个 active leader
- **Reconcile 串行**: 同一资源的 Reconcile 调用由 controller-runtime 保证串行执行
- **多控制器并发**: Sandbox/SandboxClaim/WarmPool 三个控制器可以并发运行

### 6.2 错误处理策略

- **错误聚合**: 使用 `errors.Join()` 聚合所有子资源的错误，确保所有操作都被尝试
- **状态反映**: 错误通过 `Ready` Condition 的 `Reason` 和 `Message` 字段暴露给用户
- **自动重试**: 返回错误时，controller-runtime 会自动重新排队进行重试（指数退避）
- **条件重排**: 通过 `ctrl.Result{RequeueAfter: duration}` 实现定时重新协调

### 6.3 关键错误场景

| 场景 | 错误处理 | Condition 状态 |
|------|---------|---------------|
| Sandbox 不存在 | 忽略 (NotFound) | N/A |
| PVC 创建失败 | 返回错误，自动重试 | `Ready=False, Reason=ReconcilerError` |
| Pod 创建失败 | 返回错误，自动重试 | `Ready=False, Reason=ReconcilerError` |
| Service 创建失败 | 返回错误，自动重试 | `Ready=False, Reason=ReconcilerError` |
| SandboxTemplate 不存在 | 返回 ErrTemplateNotFound | `Ready=False, Reason=TemplateNotFound` |
| Sandbox 归属冲突 | 返回错误，不重试 | `Ready=False, Reason=ReconcilerError` |

---

## 7. 性能优化点

1. **标签选择器**: 使用 FNV-1a 哈希标签快速定位子资源，避免名称长度限制
2. **WarmPool 预热**: 提前创建 Pod，减少 SandboxClaim 分配时的等待时间
3. **休眠模式**: 支持 `replicas=0` 停止 Pod 但保留 PVC，节省资源同时保持状态
4. **定时删除**: 通过 `RequeueAfter` 精确控制过期检查时间，避免频繁轮询
5. **DeepCopy 检查**: 更新 Status 前先检查是否有实际变化，减少不必要的 API 调用

---

**📌 提示**: 理解这些调用链后，你可以快速定位问题发生的位置，例如：
- Pod 未创建 → 检查 `reconcilePod()` 的条件分支
- Service DNS 不可用 → 检查 `reconcileService()` 的 ServiceFQDN 计算
- WarmPool Pod 未被领养 → 检查 `tryAdoptPodFromPool()` 的标签过滤逻辑
