# 04-modules.md - 模块依赖与数据流

本文档详细描述 agent-sandbox 项目的模块依赖关系、核心数据结构及数据流动方式。

---

## 一、模块架构概览

### 1.1 整体模块依赖关系

```mermaid
graph TD
    subgraph "程序入口"
        Main[cmd/agent-sandbox-controller/main.go<br/>程序启动、Manager 初始化]
    end

    subgraph "核心模块 Core"
        CoreAPI[api/v1alpha1<br/>Sandbox CRD 定义]
        CoreCtrl[controllers<br/>SandboxReconciler]
    end

    subgraph "扩展模块 Extensions"
        ExtAPI[extensions/api/v1alpha1<br/>SandboxClaim/Template/WarmPool CRDs]
        ExtCtrl[extensions/controllers<br/>Claim/WarmPool Reconcilers]
    end

    subgraph "外部依赖"
        K8sAPI[k8s.io/api/core/v1<br/>Pod, Service, PVC]
        K8sClient[k8s.io/client-go<br/>Kubernetes Client]
        CtrlRuntime[controller-runtime<br/>调谐框架]
    end

    Main -->|启动核心控制器| CoreCtrl
    Main -->|启动扩展控制器<br/>--extensions| ExtCtrl
    Main -->|注册 Scheme| CoreAPI
    Main -->|注册 Scheme| ExtAPI

    CoreCtrl -->|读写| CoreAPI
    CoreCtrl -->|创建管理| K8sAPI
    CoreCtrl -->|使用| CtrlRuntime
    CoreCtrl -->|使用| K8sClient

    ExtCtrl -->|读写| ExtAPI
    ExtCtrl -->|创建| CoreAPI
    ExtCtrl -->|查询/创建| K8sAPI
    ExtCtrl -->|复用工具函数<br/>NameHash| CoreCtrl
    ExtCtrl -->|使用| CtrlRuntime
    ExtCtrl -->|使用| K8sClient

    ExtAPI -->|引用类型<br/>PodTemplate| CoreAPI

    style Main fill:#e1ffe1
    style CoreAPI fill:#e1f5ff
    style CoreCtrl fill:#ffe1e1
    style ExtAPI fill:#fff4e1
    style ExtCtrl fill:#ffe1cc
```

### 1.2 模块职责说明

| 模块 | 路径 | 职责 | 主要导出 |
|------|------|------|----------|
| **程序入口** | `/cmd/agent-sandbox-controller/` | 初始化 Manager、注册控制器、启动调谐循环 | `main()` |
| **核心 API** | `/api/v1alpha1/` | 定义 Sandbox CRD | `Sandbox`, `SandboxSpec`, `SandboxStatus` |
| **核心控制器** | `/controllers/` | 调谐 Sandbox 资源，管理 Pod/Service/PVC | `SandboxReconciler`, `NameHash()` |
| **扩展 API** | `/extensions/api/v1alpha1/` | 定义扩展 CRD | `SandboxClaim`, `SandboxTemplate`, `SandboxWarmPool` |
| **扩展控制器** | `/extensions/controllers/` | 调谐扩展资源，实现预热池和模板化创建 | `SandboxClaimReconciler`, `SandboxWarmPoolReconciler` |

---

## 二、核心数据结构

### 2.1 核心 API 数据结构

#### (1) `Sandbox` - 核心资源对象
**文件**: `/home/user/agent-sandbox/api/v1alpha1/sandbox_types.go:148`

```go
type Sandbox struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   SandboxSpec   `json:"spec,omitempty"`
    Status SandboxStatus `json:"status,omitempty"`
}
```

**职责**:
- 表示一个隔离的、有状态的、单例工作负载
- 提供稳定的网络身份（通过 Service）和持久化存储（通过 PVC）

---

#### (2) `SandboxSpec` - 期望状态定义
**文件**: `api/v1alpha1/sandbox_types.go:94`

```go
type SandboxSpec struct {
    // Pod 模板，定义如何创建 Pod
    PodTemplate PodTemplate `json:"podTemplate"`

    // PVC 模板列表，定义持久化存储
    VolumeClaimTemplates []PersistentVolumeClaimTemplate `json:"volumeClaimTemplates,omitempty"`

    // 定时删除时间（RFC3339 格式）
    ShutdownTime *metav1.Time `json:"shutdownTime,omitempty"`

    // 副本数（仅支持 0 或 1）
    // - 1: 正常运行
    // - 0: 休眠模式（删除 Pod，保留 PVC）
    // +kubebuilder:default=1
    // +kubebuilder:validation:Minimum=0
    // +kubebuilder:validation:Maximum=1
    Replicas *int32 `json:"replicas,omitempty"`
}
```

**职责**:
- 定义 Sandbox 的期望状态
- 支持休眠模式（replicas=0）实现资源节省

---

#### (3) `SandboxStatus` - 观测状态
**文件**: `api/v1alpha1/sandbox_types.go:123`

```go
type SandboxStatus struct {
    // Service 的 FQDN (例如: my-sandbox.default.svc.cluster.local)
    ServiceFQDN string `json:"serviceFQDN,omitempty"`

    // Service 名称
    Service string `json:"service,omitempty"`

    // 状态条件列表
    Conditions []metav1.Condition `json:"conditions,omitempty"`

    // 当前副本数
    Replicas int32 `json:"replicas"`

    // Label Selector 字符串
    LabelSelector string `json:"labelSelector,omitempty"`
}
```

**职责**:
- 反映 Sandbox 的实际运行状态
- 提供服务访问地址（ServiceFQDN）

---

#### (4) `PodTemplate` - Pod 模板
**文件**: `api/v1alpha1/sandbox_types.go:73`

```go
type PodTemplate struct {
    // 元数据（Labels 和 Annotations）
    Metadata *PodMetadata `json:"metadata,omitempty"`

    // Pod 规范（容器、卷、调度等）
    Spec corev1.PodSpec `json:"spec"`
}
```

**职责**:
- 定义如何创建 Pod
- 区别于 `corev1.PodTemplateSpec`，支持自定义元数据处理

---

### 2.2 扩展 API 数据结构

#### (1) `SandboxClaim` - 声明式 Sandbox 请求
**文件**: `/home/user/agent-sandbox/extensions/api/v1alpha1/sandboxclaim_types.go:73`

```go
type SandboxClaim struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   SandboxClaimSpec   `json:"spec,omitempty"`
    Status SandboxClaimStatus `json:"status,omitempty"`
}

type SandboxClaimSpec struct {
    // 引用的 SandboxTemplate
    TemplateRef SandboxTemplateRef `json:"templateRef"`
}

type SandboxClaimStatus struct {
    // 创建的 Sandbox 名称
    SandboxName string `json:"sandboxName,omitempty"`

    // 状态条件
    Conditions []metav1.Condition `json:"conditions,omitempty"`
}
```

**职责**:
- 用户通过 Claim 请求 Sandbox，而无需直接编写 Sandbox Spec
- 支持从预热池快速分配 Pod

---

#### (2) `SandboxTemplate` - 可复用模板
**文件**: `/home/user/agent-sandbox/extensions/api/v1alpha1/sandboxtemplate_types.go:57`

```go
type SandboxTemplate struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec SandboxTemplateSpec `json:"spec,omitempty"`
}

type SandboxTemplateSpec struct {
    // Pod 模板（复用核心 API 的 PodTemplate）
    PodTemplate sandboxv1alpha1.PodTemplate `json:"podTemplate"`

    // PVC 模板列表
    VolumeClaimTemplates []sandboxv1alpha1.PersistentVolumeClaimTemplate `json:"volumeClaimTemplates,omitempty"`

    // 定时删除时间
    ShutdownTime *metav1.Time `json:"shutdownTime,omitempty"`
}
```

**职责**:
- 定义可复用的 Sandbox 配置
- 被 SandboxClaim 和 SandboxWarmPool 引用

---

#### (3) `SandboxWarmPool` - 预热池
**文件**: `/home/user/agent-sandbox/extensions/api/v1alpha1/sandboxwarmpool_types.go:50`

```go
type SandboxWarmPool struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   SandboxWarmPoolSpec   `json:"spec,omitempty"`
    Status SandboxWarmPoolStatus `json:"status,omitempty"`
}

type SandboxWarmPoolSpec struct {
    // 预热池中期望的 Pod 数量
    Replicas int32 `json:"replicas"`

    // 引用的 SandboxTemplate
    TemplateRef SandboxTemplateRef `json:"templateRef"`
}

type SandboxWarmPoolStatus struct {
    // 当前池中的 Pod 数量
    Replicas int32 `json:"replicas"`
}
```

**职责**:
- 维护一个预热 Pod 池，加速 Sandbox 创建
- SandboxClaim 可以从池中快速领取 Pod

---

### 2.3 控制器数据结构

#### (1) `SandboxReconciler` - Sandbox 控制器
**文件**: `/home/user/agent-sandbox/controllers/sandbox_controller.go:61`

```go
type SandboxReconciler struct {
    client.Client
    Scheme *runtime.Scheme
}
```

**关键方法**:
```go
// 主调谐函数
func (r *SandboxReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error)

// 调谐子资源（Pod, Service, PVC）
func (r *SandboxReconciler) reconcileChildResources(ctx, sandbox) error

// 创建/更新 Pod
func (r *SandboxReconciler) reconcilePod(ctx, sandbox, nameHash) (*corev1.Pod, error)

// 创建/更新 Service
func (r *SandboxReconciler) reconcileService(ctx, sandbox, nameHash) (*corev1.Service, error)

// 创建 PVCs
func (r *SandboxReconciler) reconcilePVCs(ctx, sandbox) error
```

**职责**:
- 监听 Sandbox 资源变化
- 创建和管理 Pod、Service、PVC
- 更新 Sandbox 状态

---

#### (2) `SandboxClaimReconciler` - Claim 控制器
**文件**: `/home/user/agent-sandbox/extensions/controllers/sandboxclaim_controller.go:45`

```go
type SandboxClaimReconciler struct {
    client.Client
    Scheme *runtime.Scheme
}
```

**关键方法**:
```go
// 主调谐函数
func (r *SandboxClaimReconciler) Reconcile(ctx, req) (ctrl.Result, error)

// 获取或创建 Sandbox
func (r *SandboxClaimReconciler) getOrCreateSandbox(ctx, claim, template) (*Sandbox, error)

// 从预热池领取 Pod
func (r *SandboxClaimReconciler) tryAdoptPodFromPool(ctx, claim, sandbox) (*corev1.Pod, error)

// 获取 SandboxTemplate
func (r *SandboxClaimReconciler) getTemplate(ctx, claim) (*SandboxTemplate, error)
```

**职责**:
- 监听 SandboxClaim 资源
- 从 SandboxTemplate 创建 Sandbox
- 尝试从预热池领取 Pod（加速创建）

---

#### (3) `SandboxWarmPoolReconciler` - 预热池控制器
**文件**: `/home/user/agent-sandbox/extensions/controllers/sandboxwarmpool_controller.go:44`

```go
type SandboxWarmPoolReconciler struct {
    client.Client
    Scheme *runtime.Scheme
}
```

**关键方法**:
```go
// 主调谐函数
func (r *SandboxWarmPoolReconciler) Reconcile(ctx, req) (ctrl.Result, error)

// 调谐池中的 Pod 数量
func (r *SandboxWarmPoolReconciler) reconcilePool(ctx, warmPool) error

// 创建池中的 Pod
func (r *SandboxWarmPoolReconciler) createPoolPod(ctx, warmPool, poolNameHash) error

// 领养孤儿 Pod
func (r *SandboxWarmPoolReconciler) adoptPod(ctx, warmPool, pod) error
```

**职责**:
- 监听 SandboxWarmPool 资源
- 维护池中的 Pod 数量（扩容/缩容）
- 为 Pod 打上预热池标签

---

## 三、模块间的数据流动

### 3.1 核心流程：创建 Sandbox

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as K8s API Server
    participant SC as SandboxReconciler
    participant K8s as Kubernetes

    User->>API: kubectl apply -f sandbox.yaml<br/>创建 Sandbox CR
    activate API
    API-->>User: Sandbox created
    deactivate API

    API->>SC: 触发 Reconcile 事件
    activate SC

    SC->>SC: checkSandboxExpiry()<br/>检查 spec.shutdownTime
    alt 已过期
        SC->>API: 删除 Sandbox
        SC-->>API: Return (已删除)
    end

    SC->>SC: reconcileChildResources()

    Note over SC: 步骤 1: 创建 PVCs
    SC->>SC: reconcilePVCs()
    loop 遍历 spec.volumeClaimTemplates
        SC->>K8s: 创建 PersistentVolumeClaim
        K8s-->>SC: PVC created
    end

    Note over SC: 步骤 2: 创建 Pod
    SC->>SC: reconcilePod()
    SC->>SC: NameHash(sandbox.Name)<br/>计算 FNV-1a 哈希
    SC->>K8s: 创建 Pod<br/>labels: agents.x-k8s.io/sandbox-name-hash
    K8s-->>SC: Pod created

    Note over SC: 步骤 3: 创建 Service
    SC->>SC: reconcileService()
    SC->>K8s: 创建 Headless Service<br/>(ClusterIP: None)
    K8s-->>SC: Service created

    Note over SC: 步骤 4: 更新状态
    SC->>SC: computeReadyCondition()<br/>计算 Ready 状态
    SC->>API: 更新 Sandbox.Status<br/>- ServiceFQDN<br/>- Conditions<br/>- Replicas

    deactivate SC
```

**关键函数调用链**:
```
SandboxReconciler.Reconcile()                      @ controllers/sandbox_controller.go:81
├── checkSandboxExpiry()                           @ controllers/sandbox_controller.go:507
├── reconcileChildResources()                      @ controllers/sandbox_controller.go:126
│   ├── reconcilePVCs()                            @ controllers/sandbox_controller.go:435
│   │   └── client.Create(PVC)                     @ 使用 controller-runtime client
│   ├── reconcilePod()                             @ controllers/sandbox_controller.go:293
│   │   ├── NameHash()                             @ controllers/sandbox_controller.go:236
│   │   └── client.Patch(Pod)                      @ Server-Side Apply
│   └── reconcileService()                         @ controllers/sandbox_controller.go:246
│       └── client.Patch(Service)                  @ Server-Side Apply
├── computeReadyCondition()                        @ controllers/sandbox_controller.go:532
└── client.Status().Update(Sandbox)                @ 更新状态
```

---

### 3.2 扩展流程：通过 SandboxClaim 创建

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as K8s API Server
    participant ClaimCtrl as SandboxClaimReconciler
    participant SandboxCtrl as SandboxReconciler
    participant K8s as Kubernetes

    User->>API: kubectl apply -f claim.yaml<br/>创建 SandboxClaim
    API-->>User: Claim created

    API->>ClaimCtrl: 触发 Reconcile
    activate ClaimCtrl

    ClaimCtrl->>ClaimCtrl: getTemplate(claim)
    ClaimCtrl->>API: 获取 SandboxTemplate
    API-->>ClaimCtrl: 返回 Template

    Note over ClaimCtrl: 尝试从预热池领取 Pod
    ClaimCtrl->>ClaimCtrl: tryAdoptPodFromPool()
    ClaimCtrl->>API: 列出 Pod<br/>labels:<br/>  pool: warmpool-hash<br/>  sandbox-template-ref-hash: template-hash

    alt 预热池有可用 Pod
        API-->>ClaimCtrl: 返回 Pod-A
        ClaimCtrl->>API: 更新 Pod-A<br/>- 移除 pool 标签<br/>- 移除 sandbox-template-ref-hash 标签
        ClaimCtrl->>ClaimCtrl: createSandbox(pod-name=Pod-A)
        ClaimCtrl->>API: 创建 Sandbox<br/>annotations: agents.x-k8s.io/pod-name=Pod-A
    else 预热池无可用 Pod
        ClaimCtrl->>ClaimCtrl: createSandbox()
        ClaimCtrl->>API: 创建 Sandbox<br/>（不带 pod-name 注解）
    end

    ClaimCtrl->>API: 更新 Claim.Status.SandboxName
    deactivate ClaimCtrl

    API->>SandboxCtrl: 触发 Sandbox Reconcile
    activate SandboxCtrl

    alt Sandbox 有 pod-name 注解
        SandboxCtrl->>API: 获取指定的 Pod
        SandboxCtrl->>API: 设置 OwnerReference<br/>建立 Sandbox → Pod 控制关系
        SandboxCtrl->>API: 更新 Pod
    else 无 pod-name 注解
        SandboxCtrl->>K8s: 创建新 Pod
    end

    SandboxCtrl->>K8s: 创建 Service 和 PVCs
    SandboxCtrl->>API: 更新 Sandbox.Status
    deactivate SandboxCtrl
```

**关键函数调用链**:
```
SandboxClaimReconciler.Reconcile()                 @ extensions/controllers/sandboxclaim_controller.go:58
├── getTemplate()                                  @ extensions/controllers/sandboxclaim_controller.go:318
│   └── client.Get(SandboxTemplate)
├── tryAdoptPodFromPool()                          @ extensions/controllers/sandboxclaim_controller.go:172
│   ├── client.List(Pods) - 查询池中的 Pod
│   └── client.Update(Pod) - 移除池标签
├── getOrCreateSandbox()                           @ extensions/controllers/sandboxclaim_controller.go:289
│   └── createSandbox()                            @ extensions/controllers/sandboxclaim_controller.go:242
│       └── client.Create(Sandbox)
└── client.Status().Update(Claim)                  @ 更新 Claim 状态
```

---

### 3.3 扩展流程：预热池管理

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as K8s API Server
    participant PoolCtrl as SandboxWarmPoolReconciler

    User->>API: kubectl apply -f warmpool.yaml<br/>创建 SandboxWarmPool (spec.replicas=5)
    API-->>User: WarmPool created

    API->>PoolCtrl: 触发 Reconcile
    activate PoolCtrl

    PoolCtrl->>PoolCtrl: getTemplate(warmPool)
    PoolCtrl->>API: 获取 SandboxTemplate
    API-->>PoolCtrl: 返回 Template

    PoolCtrl->>PoolCtrl: reconcilePool()
    PoolCtrl->>API: 列出池中的 Pod<br/>label: agents.x-k8s.io/pool=warmpool-hash
    API-->>PoolCtrl: 当前 0 个 Pod

    Note over PoolCtrl: 扩容：创建 5 个 Pod
    loop 创建 Pod × 5
        PoolCtrl->>PoolCtrl: createPoolPod()
        PoolCtrl->>PoolCtrl: NameHash(warmPool.Name)<br/>计算池哈希
        PoolCtrl->>API: 创建 Pod<br/>labels:<br/>  pool: warmpool-hash<br/>  sandbox-template-ref-hash: template-hash
        API-->>PoolCtrl: Pod created
    end

    PoolCtrl->>API: 更新 Status.Replicas=5
    deactivate PoolCtrl

    Note over User,PoolCtrl: === 场景 2: 缩容 ===

    User->>API: kubectl patch warmpool <br/>--patch '{"spec":{"replicas":2}}'
    API->>PoolCtrl: 触发 Reconcile
    activate PoolCtrl

    PoolCtrl->>PoolCtrl: reconcilePool()
    PoolCtrl->>API: 列出池中的 Pod
    API-->>PoolCtrl: 当前 5 个 Pod

    Note over PoolCtrl: 缩容：删除 3 个最新的 Pod
    PoolCtrl->>PoolCtrl: 排序 Pod (newest first)
    loop 删除 Pod × 3
        PoolCtrl->>API: 删除 Pod
    end

    PoolCtrl->>API: 更新 Status.Replicas=2
    deactivate PoolCtrl
```

**关键函数调用链**:
```
SandboxWarmPoolReconciler.Reconcile()              @ extensions/controllers/sandboxwarmpool_controller.go:53
├── getTemplate()                                  @ extensions/controllers/sandboxwarmpool_controller.go:150
│   └── client.Get(SandboxTemplate)
├── reconcilePool()                                @ extensions/controllers/sandboxwarmpool_controller.go:91
│   ├── client.List(Pods) - 查询池中的 Pod
│   ├── createPoolPod()                            @ extensions/controllers/sandboxwarmpool_controller.go:203
│   │   ├── NameHash(warmPool.Name)
│   │   └── client.Create(Pod)
│   ├── adoptPod()                                 @ extensions/controllers/sandboxwarmpool_controller.go:195
│   │   └── client.Update(Pod) - 设置 OwnerReference
│   └── client.Delete(Pod) - 缩容时删除多余 Pod
└── client.Status().Update(WarmPool)               @ 更新状态
```

---

## 四、关键标签和注解

### 4.1 标签 (Labels)

| 标签 Key | 定义位置 | 用途 | 值示例 |
|---------|----------|------|--------|
| `agents.x-k8s.io/sandbox-name-hash` | `controllers/sandbox_controller.go:45` | 标识 Sandbox 拥有的资源 (Pod, Service) | `a5b3c2d1` (FNV-1a hash) |
| `agents.x-k8s.io/pool` | `extensions/controllers/sandboxwarmpool_controller.go:39` | 标识 Pod 属于哪个预热池 | `warmpool-name-hash` |
| `agents.x-k8s.io/sandbox-template-ref-hash` | `extensions/controllers/sandboxwarmpool_controller.go:40` | 标识 Pod 基于哪个 SandboxTemplate 创建 | `template-hash` |

**标签用途说明**:
- **资源查找**: 控制器通过标签快速查找子资源
- **预热池匹配**: SandboxClaimReconciler 通过 `pool` 和 `sandbox-template-ref-hash` 标签查找可用的预热 Pod
- **名称哈希**: 使用 FNV-1a 哈希避免标签值长度限制 (最大 63 字符)

---

### 4.2 注解 (Annotations)

| 注解 Key | 定义位置 | 用途 | 值示例 |
|---------|----------|------|--------|
| `agents.x-k8s.io/pod-name` | `controllers/sandbox_controller.go:46` | Sandbox 注解：指定要复用的 Pod 名称 | `my-pod-abc123` |

**注解用途说明**:
- 当 Sandbox 有 `agents.x-k8s.io/pod-name` 注解时，SandboxReconciler 不会创建新 Pod，而是领养指定的 Pod
- 这是预热池机制的核心：SandboxClaimReconciler 从池中领取 Pod 后，在 Sandbox 上设置此注解

---

## 五、Kubernetes API 接口

本项目作为 Kubernetes Controller，通过 **Custom Resource Definitions (CRDs)** 扩展 Kubernetes API。用户通过 `kubectl` 或 Kubernetes Client 与这些 CRD 交互。

### 5.1 核心 API Group: `agents.x-k8s.io/v1alpha1`

| 资源类型 | 定义文件 | 用途 | 示例操作 |
|---------|---------|------|---------|
| `Sandbox` | `api/v1alpha1/sandbox_types.go` | 隔离的单例工作负载 | `kubectl apply -f sandbox.yaml` |

**Sandbox API 字段**:

| 字段路径 | 类型 | 说明 | 默认值 |
|---------|------|------|--------|
| `spec.podTemplate` | `PodTemplate` | Pod 模板 | 必填 |
| `spec.volumeClaimTemplates` | `[]PersistentVolumeClaimTemplate` | PVC 模板列表 | `[]` |
| `spec.shutdownTime` | `*metav1.Time` | 定时删除时间 (RFC3339) | `nil` |
| `spec.replicas` | `*int32` | 副本数 (0 或 1) | `1` |
| `status.serviceFQDN` | `string` | Service 的 FQDN | 由控制器填充 |
| `status.conditions` | `[]metav1.Condition` | 状态条件 | 由控制器填充 |

---

### 5.2 扩展 API Group: `extensions.agents.x-k8s.io/v1alpha1`

| 资源类型 | 定义文件 | 用途 | 示例操作 |
|---------|---------|------|---------|
| `SandboxClaim` | `extensions/api/v1alpha1/sandboxclaim_types.go` | 声明式请求 Sandbox | `kubectl apply -f claim.yaml` |
| `SandboxTemplate` | `extensions/api/v1alpha1/sandboxtemplate_types.go` | 可复用的 Sandbox 模板 | `kubectl apply -f template.yaml` |
| `SandboxWarmPool` | `extensions/api/v1alpha1/sandboxwarmpool_types.go` | 预热 Pod 池 | `kubectl apply -f warmpool.yaml` |

**SandboxClaim API 字段**:

| 字段路径 | 类型 | 说明 |
|---------|------|------|
| `spec.templateRef.name` | `string` | 引用的 SandboxTemplate 名称 |
| `spec.templateRef.namespace` | `string` | 引用的命名空间 |
| `status.sandboxName` | `string` | 创建的 Sandbox 名称 |

**SandboxTemplate API 字段**:

| 字段路径 | 类型 | 说明 |
|---------|------|------|
| `spec.podTemplate` | `PodTemplate` | Pod 模板 |
| `spec.volumeClaimTemplates` | `[]PersistentVolumeClaimTemplate` | PVC 模板列表 |

**SandboxWarmPool API 字段**:

| 字段路径 | 类型 | 说明 |
|---------|------|------|
| `spec.replicas` | `int32` | 预热池中期望的 Pod 数量 |
| `spec.templateRef.name` | `string` | 引用的 SandboxTemplate 名称 |
| `status.replicas` | `int32` | 当前池中的 Pod 数量 |

---

## 六、数据流总结

### 6.1 数据流向图

```mermaid
graph LR
    subgraph "用户层"
        U[用户 kubectl/Client]
    end

    subgraph "API 层"
        AS[Kubernetes API Server]
    end

    subgraph "控制器层"
        SC[SandboxReconciler]
        CC[ClaimReconciler]
        PC[PoolReconciler]
    end

    subgraph "资源层"
        CR[Custom Resources<br/>Sandbox/Claim/Pool]
        K8sR[Kubernetes Resources<br/>Pod/Service/PVC]
    end

    U -->|kubectl apply| AS
    AS -->|存储| CR
    CR -->|Watch 事件| SC
    CR -->|Watch 事件| CC
    CR -->|Watch 事件| PC

    SC -->|创建/更新| K8sR
    CC -->|创建| CR
    PC -->|创建| K8sR

    K8sR -->|状态变化| SC
    SC -->|更新 Status| CR
    CC -->|更新 Status| CR
    PC -->|更新 Status| CR

    CR -->|读取状态| U
```

### 6.2 核心数据流

1. **用户 → API Server → CRD 存储**
   - 用户通过 `kubectl` 或 Kubernetes Client 创建 CR (Custom Resource)
   - API Server 验证并持久化到 etcd

2. **API Server → Reconciler (Watch 机制)**
   - Controller 通过 Watch API 监听 CR 变化
   - 触发 Reconcile 函数

3. **Reconciler → Kubernetes Resources**
   - SandboxReconciler: 创建 Pod、Service、PVC
   - ClaimReconciler: 创建 Sandbox
   - PoolReconciler: 创建预热 Pod

4. **Kubernetes Resources → Reconciler → CRD Status**
   - Reconciler 观察 Pod/Service 状态
   - 更新 CR 的 `status` 字段

5. **CRD Status → 用户**
   - 用户通过 `kubectl get` 查看资源状态
   - 或通过 Kubernetes Client 读取

---

## 七、外部依赖关系

### 7.1 Go 模块依赖

根据 `/home/user/agent-sandbox/go.mod`:

| 依赖模块 | 版本 | 用途 |
|---------|------|------|
| `k8s.io/api` | `v0.34.1` | Kubernetes 核心 API 类型 (Pod, Service, PVC) |
| `k8s.io/apimachinery` | `v0.34.1` | 元数据类型 (`metav1.ObjectMeta`, `metav1.Condition`) |
| `k8s.io/client-go` | `v0.34.1` | Kubernetes 客户端库 |
| `sigs.k8s.io/controller-runtime` | `v0.22.2` | 控制器框架 (Manager, Reconciler, Client) |
| `k8s.io/klog/v2` | `v2.130.1` | 结构化日志库 |

### 7.2 依赖关系图

```mermaid
graph TD
    subgraph "agent-sandbox 项目"
        A[api/v1alpha1]
        C[controllers]
        M[cmd/main]
        EA[extensions/api/v1alpha1]
        EC[extensions/controllers]
    end

    subgraph "controller-runtime"
        MGR[Manager]
        REC[Reconciler Interface]
        CLIENT[Client Interface]
    end

    subgraph "k8s.io"
        COREV1[api/core/v1]
        META[apimachinery/meta/v1]
        CLIENTGO[client-go]
    end

    M --> MGR
    C --> REC
    C --> CLIENT
    EC --> REC
    EC --> CLIENT

    MGR --> CLIENTGO
    CLIENT --> CLIENTGO

    A --> COREV1
    A --> META
    EA --> COREV1
    EA --> META

    C --> A
    EC --> A
    EC --> EA
```

---

## 八、工具函数与辅助模块

### 8.1 `NameHash()` 函数

**定义**: `controllers/sandbox_controller.go:236`

```go
func NameHash(objectName string) string {
    h := fnv.New32a()
    h.Write([]byte(objectName))
    return fmt.Sprintf("%x", h.Sum32())
}
```

**用途**:
- 计算对象名称的 FNV-1a 哈希值
- 用作标签值，避免 Kubernetes 标签值长度限制 (最大 63 字符)

**使用场景**:
- SandboxReconciler: `agents.x-k8s.io/sandbox-name-hash: NameHash(sandbox.Name)`
- SandboxWarmPoolReconciler: `agents.x-k8s.io/pool: NameHash(warmPool.Name)`

---

### 8.2 `checkSandboxExpiry()` 函数

**定义**: `controllers/sandbox_controller.go:507`

```go
func checkSandboxExpiry(sandbox *v1alpha1.Sandbox) (expired bool, requeueAfter time.Duration) {
    if sandbox.Spec.ShutdownTime == nil {
        return false, 0
    }

    now := time.Now()
    shutdownTime := sandbox.Spec.ShutdownTime.Time

    if now.After(shutdownTime) {
        return true, 0 // 已过期
    }

    return false, shutdownTime.Sub(now) // 未过期，返回等待时间
}
```

**用途**:
- 检查 Sandbox 是否到达定时删除时间
- 返回是否过期和重新入队的延迟时间

---

## 九、总结

### 9.1 模块职责总结

| 模块 | 输入 | 处理 | 输出 |
|------|------|------|------|
| **SandboxReconciler** | Sandbox CR | 创建 Pod/Service/PVC<br/>检查过期时间<br/>更新状态 | Kubernetes Resources<br/>Sandbox.Status |
| **SandboxClaimReconciler** | SandboxClaim CR | 获取 SandboxTemplate<br/>从预热池领取 Pod<br/>创建 Sandbox | Sandbox CR<br/>Claim.Status |
| **SandboxWarmPoolReconciler** | SandboxWarmPool CR | 维护预热 Pod 数量<br/>扩容/缩容 | 预热 Pods<br/>WarmPool.Status |

### 9.2 关键设计模式

1. **Owner Reference 模式**
   - Sandbox 拥有 Pod、Service、PVC
   - 删除 Sandbox 时自动级联删除子资源

2. **Server-Side Apply**
   - 使用 `client.Patch()` 实现声明式资源管理
   - FieldOwner: `sandbox-controller`

3. **Label Selector 模式**
   - 通过标签查找子资源
   - 使用 NameHash 避免名称长度限制

4. **Annotation 传递模式**
   - 通过 `agents.x-k8s.io/pod-name` 注解复用预热 Pod
   - 解耦 Claim 和 Sandbox 控制器

5. **Requeue 模式**
   - 定时删除：计算延迟时间后重新入队
   - 预热池扩容：分批创建 Pod 后重新入队

---

**文档版本**: 1.0
**最后更新**: 2025-11-17
**维护者**: Claude Code
