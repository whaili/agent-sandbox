# 05-architecture.md - 系统架构

本文档描述 agent-sandbox 项目的整体系统架构，包括目录结构、启动流程、核心调用链、模块依赖关系和外部依赖。

---

## 1. 系统整体架构综述

agent-sandbox 是一个基于 Kubernetes Operator 模式构建的控制器项目，用于管理隔离的、有状态的、单例的工作负载（Sandbox）。项目采用标准的 Kubernetes CRD + Controller 架构，主要由以下几个层次组成：

### 1.1 架构层次

```
┌─────────────────────────────────────────────────────────┐
│              Kubernetes API Server                       │
│  (Sandbox/SandboxClaim/SandboxTemplate/SandboxWarmPool)  │
└────────────────────┬────────────────────────────────────┘
                     │ Watch & Reconcile
┌────────────────────▼────────────────────────────────────┐
│           Controller Manager (main.go)                   │
│  ┌──────────────────┐  ┌─────────────────────────────┐  │
│  │ SandboxReconciler│  │  Extensions Controllers     │  │
│  │  (Core)          │  │  - SandboxClaimReconciler   │  │
│  └──────────────────┘  │  - SandboxWarmPoolReconciler│  │
│                        └─────────────────────────────┘  │
└────────────────────┬────────────────────────────────────┘
                     │ Create/Update/Delete
┌────────────────────▼────────────────────────────────────┐
│           Kubernetes Resources                           │
│  ┌──────┐  ┌─────────┐  ┌──────────────────────────┐   │
│  │ Pod  │  │ Service │  │ PersistentVolumeClaim   │   │
│  └──────┘  └─────────┘  └──────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### 1.2 核心设计原则

1. **Controller Pattern**: 使用 Kubernetes Operator 模式，通过 Reconcile 循环不断协调集群状态
2. **声明式 API**: 用户通过 Sandbox CRD 声明期望状态，控制器负责实现
3. **Owner Reference**: 使用 Owner Reference 机制确保资源级联删除
4. **Server-Side Apply**: 使用 Field Owner 模式避免字段冲突
5. **Label Selector**: 使用 FNV-1a 哈希标签选择子资源
6. **可扩展性**: 通过 extensions 模块支持高级功能（模板、声明、预热池）

---

## 2. 顶层目录表

| 目录                           | 作用                                   | 关键文件                                            |
|--------------------------------|----------------------------------------|-----------------------------------------------------|
| `api/v1alpha1/`                | 核心 CRD 定义（Sandbox）               | `sandbox_types.go`, `groupversion_info.go`          |
| `cmd/agent-sandbox-controller/`| 控制器入口程序                         | `main.go`                                           |
| `controllers/`                 | 核心控制器实现                         | `sandbox_controller.go`                             |
| `extensions/api/v1alpha1/`     | 扩展 CRD 定义                          | `sandboxclaim_types.go`, `sandboxtemplate_types.go` |
| `extensions/controllers/`      | 扩展控制器实现                         | `sandboxclaim_controller.go`, `sandboxwarmpool_controller.go` |
| `extensions/examples/`         | 扩展功能示例                           | YAML 文件                                           |
| `test/e2e/`                    | 端到端测试                             | `basic_test.go`, `shutdown_test.go`, `framework/`  |
| `test/e2e/framework/`          | 测试框架                               | `testcontext.go`, `predicates.go`                   |
| `dev/tools/`                   | 开发工具脚本（Python）                 | `create-kind-cluster`, `deploy-to-kube`, `test-unit`|
| `dev/ci/`                      | CI 脚本                                | `presubmits/test-e2e`                               |
| `k8s/crds/`                    | 生成的 CRD YAML                        | `agents.x-k8s.io_sandboxes.yaml`                    |
| `examples/`                    | 示例配置                               | 各种 Sandbox 使用示例                               |
| `clients/python/`              | Python 客户端库                        | Python SDK                                          |
| `images/agent-sandbox-controller/` | 容器镜像构建                      | Dockerfile                                          |
| `site/`                        | Hugo/Docsy 文档站点                    | 文档内容                                            |
| `docs/`                        | 项目文档                               | `development.md`, `keps/`, `claude/`                |

---

## 3. 启动流程图

```mermaid
flowchart TD
    Start([开始]) --> ParseFlags[解析命令行参数]
    ParseFlags --> SetupLogger[配置 zap Logger]
    SetupLogger --> InitScheme[初始化 Scheme]
    InitScheme --> CheckExtensions{是否启用 extensions?}

    CheckExtensions -->|是| AddExtScheme[注册 Extensions Scheme]
    CheckExtensions -->|否| CreateManager[创建 Controller Manager]
    AddExtScheme --> CreateManager

    CreateManager --> SetupSandboxCtrl[设置 SandboxReconciler]
    SetupSandboxCtrl --> CheckExtCtrl{是否启用 extensions?}

    CheckExtCtrl -->|是| SetupClaimCtrl[设置 SandboxClaimReconciler]
    SetupClaimCtrl --> SetupWarmPoolCtrl[设置 SandboxWarmPoolReconciler]
    SetupWarmPoolCtrl --> AddHealthz
    CheckExtCtrl -->|否| AddHealthz[添加健康检查]

    AddHealthz --> AddReadyz[添加就绪检查]
    AddReadyz --> StartMgr[启动 Manager]
    StartMgr --> WatchSignal[监听系统信号]
    WatchSignal --> ReconcileLoop[进入 Reconcile 循环]
    ReconcileLoop --> End([运行中])
```

### 3.1 启动流程详细说明

**文件**: `cmd/agent-sandbox-controller/main.go`

1. **参数解析** (main:40-55)
   - `--metrics-bind-address`: Metrics 端点地址（默认 :8080）
   - `--health-probe-bind-address`: 健康检查端点地址（默认 :8081）
   - `--leader-elect`: 是否启用 Leader Election（默认 false）
   - `--extensions`: 是否启用扩展控制器（默认 false）
   - Zap Logger 配置

2. **Scheme 初始化** (main:59-62)
   - 注册 `controllers.Scheme`（包含 Sandbox CRD）
   - 如果启用 extensions，注册 `extensionsv1alpha1.AddToScheme`

3. **Manager 创建** (main:64-73)
   - 使用 `ctrl.GetConfigOrDie()` 获取 Kubernetes 配置
   - 设置 Leader Election ID: `a3317529.x-k8s.io`

4. **控制器注册** (main:75-98)
   - 核心：`SandboxReconciler`
   - 扩展（可选）：`SandboxClaimReconciler`, `SandboxWarmPoolReconciler`

5. **健康检查** (main:102-109)
   - `/healthz`: 存活探针
   - `/readyz`: 就绪探针

6. **启动** (main:112)
   - 使用 `ctrl.SetupSignalHandler()` 处理优雅关闭

---

## 4. 核心调用链时序图

### 4.1 Sandbox 创建流程

```mermaid
sequenceDiagram
    participant User as 用户/kubectl
    participant API as K8s API Server
    participant Ctrl as SandboxReconciler
    participant Client as K8s Client
    participant Pod as Pod
    participant Svc as Service
    participant PVC as PersistentVolumeClaim

    User->>API: kubectl apply -f sandbox.yaml
    API->>API: 验证 Sandbox CRD
    API->>Ctrl: Watch Event (Sandbox Created)

    Ctrl->>Ctrl: Reconcile() 被触发
    Ctrl->>Ctrl: checkSandboxExpiry()

    alt Sandbox 未过期
        Ctrl->>Ctrl: reconcileChildResources()

        Ctrl->>Ctrl: reconcilePVCs()
        loop 遍历 volumeClaimTemplates
            Ctrl->>Client: Get PVC
            alt PVC 不存在
                Ctrl->>Client: Create PVC
                Client->>PVC: 创建 PVC
            end
        end

        Ctrl->>Ctrl: reconcilePod()
        Ctrl->>Client: List Pods with label selector
        Ctrl->>Client: Get Pod by name
        alt Pod 不存在 && replicas == 1
            Ctrl->>Ctrl: 构建 Pod Spec（注入 PVC Volumes）
            Ctrl->>Client: Create Pod with Field Owner
            Client->>Pod: 创建 Pod
        end

        Ctrl->>Ctrl: reconcileService()
        Ctrl->>Client: Get Service
        alt Service 不存在
            Ctrl->>Ctrl: 构建 Headless Service
            Ctrl->>Client: Create Service
            Client->>Svc: 创建 Service
            Ctrl->>Ctrl: 计算 ServiceFQDN
        end

        Ctrl->>Ctrl: computeReadyCondition()
        Ctrl->>Ctrl: updateStatus()
        Ctrl->>API: Status().Update(sandbox)
    else Sandbox 已过期
        Ctrl->>Ctrl: handleSandboxExpiry()
        Ctrl->>Client: Delete Pod
        Ctrl->>Client: Delete Service
        Ctrl->>Ctrl: 设置 Ready=False, Reason=SandboxExpired
        Ctrl->>API: Status().Update(sandbox)
    end

    API-->>User: Sandbox Ready
```

### 4.2 Sandbox 休眠流程 (Replicas=0)

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as K8s API Server
    participant Ctrl as SandboxReconciler
    participant Client as K8s Client
    participant Pod as Pod

    User->>API: kubectl patch sandbox --patch '{"spec":{"replicas":0}}'
    API->>Ctrl: Watch Event (Sandbox Updated)

    Ctrl->>Ctrl: Reconcile() 被触发
    Ctrl->>Ctrl: reconcilePod()
    Ctrl->>Client: Get Pod

    alt Pod 存在 && replicas == 0
        Ctrl->>Client: Delete(pod)
        Client->>Pod: 删除 Pod
        Ctrl->>Ctrl: 移除 pod name annotation
        Ctrl->>API: Patch(sandbox) 移除 annotation
        Ctrl->>Ctrl: 设置 Status.Replicas = 0
        Ctrl->>Ctrl: 设置 Status.LabelSelector = ""
    end

    Note over Ctrl: PVC 和 Service 保留

    Ctrl->>Ctrl: computeReadyCondition()
    Note over Ctrl: 因为 replicas=0，podReady=true
    Ctrl->>Ctrl: updateStatus()
    Ctrl->>API: Status().Update(sandbox)
```

---

## 5. 模块依赖关系图

### 5.1 Go 模块依赖

```mermaid
graph TB
    main[cmd/agent-sandbox-controller/main.go]
    controllers[controllers/]
    api[api/v1alpha1/]
    extapi[extensions/api/v1alpha1/]
    extctrl[extensions/controllers/]

    main --> controllers
    main --> extapi
    main --> extctrl

    controllers --> api
    extctrl --> api
    extctrl --> extapi

    controllers --> k8s-client-go[k8s.io/client-go]
    controllers --> ctrl-runtime[sigs.k8s.io/controller-runtime]
    api --> k8s-apimachinery[k8s.io/apimachinery]

    style main fill:#ff9999
    style controllers fill:#99ccff
    style api fill:#99ff99
```

### 5.2 数据流图

```mermaid
flowchart LR
    User[用户] -->|kubectl apply| Sandbox[Sandbox CRD]
    Sandbox -->|Watch| Reconciler[SandboxReconciler]

    Reconciler -->|Create| Pod[Pod]
    Reconciler -->|Create| Service[Service]
    Reconciler -->|Create| PVC[PersistentVolumeClaim]

    Reconciler -->|Update| Status[Sandbox.Status]

    Pod -->|Watch| Reconciler
    Service -->|Watch| Reconciler

    Status -->|Condition| User
    Status -->|ServiceFQDN| User

    subgraph Extensions
        SandboxClaim[SandboxClaim] -->|Reference| SandboxTemplate[SandboxTemplate]
        SandboxClaim -->|Create| Sandbox
        SandboxWarmPool[SandboxWarmPool] -->|Pre-create| Sandbox
    end

    style Sandbox fill:#ff9999
    style Reconciler fill:#99ccff
    style Pod fill:#99ff99
    style Service fill:#ffff99
    style PVC fill:#ffcc99
```

### 5.3 核心函数调用树

**文件**: `controllers/sandbox_controller.go`

```
Reconcile() (81行)
├── Get(Sandbox)
├── checkSandboxExpiry() (507行)
├── handleSandboxExpiry() (467行) [如果已过期]
│   ├── Delete(Pod)
│   ├── Delete(Service)
│   └── SetStatusCondition(Ready=False)
├── reconcileChildResources() (126行) [如果未过期]
│   ├── reconcilePVCs() (435行)
│   │   └── Create(PVC) [如果不存在]
│   ├── reconcilePod() (293行)
│   │   ├── List(Pods with label selector)
│   │   ├── Get(Pod by name)
│   │   ├── Delete(Pod) [如果 replicas=0]
│   │   ├── Update(Pod) [如果已存在]
│   │   └── Create(Pod) [如果不存在]
│   ├── reconcileService() (246行)
│   │   ├── Get(Service)
│   │   └── Create(Service) [如果不存在]
│   └── computeReadyCondition() (158行)
└── updateStatus() (218行)
    └── Status().Update(Sandbox)
```

---

## 6. 外部依赖

### 6.1 Kubernetes API

agent-sandbox 完全依赖 Kubernetes API Server，不使用其他外部数据库或消息队列。

| 资源类型                    | API Group         | 用途                          |
|-----------------------------|-------------------|-------------------------------|
| Sandbox                     | agents.x-k8s.io   | 核心 CRD                      |
| SandboxClaim                | agents.x-k8s.io   | 扩展：声明式 Sandbox 请求     |
| SandboxTemplate             | agents.x-k8s.io   | 扩展：Sandbox 模板            |
| SandboxWarmPool             | agents.x-k8s.io   | 扩展：预热池管理              |
| Pod                         | core/v1           | 创建和管理工作负载            |
| Service                     | core/v1           | 提供稳定的 DNS 标识           |
| PersistentVolumeClaim       | core/v1           | 持久化存储                    |

### 6.2 容器运行时（可选）

项目支持多种容器运行时以增强隔离性：

- **gVisor**: 通过 `runtimeClassName: gvisor` 配置内核隔离
- **Kata Containers**: 通过 `runtimeClassName: kata` 配置基于 VM 的隔离
- **Default (runc)**: 默认容器运行时

配置方式：在 `Sandbox.spec.podTemplate.spec.runtimeClassName` 中指定。

### 6.3 第三方库依赖

| 库                                  | 版本         | 用途                          |
|-------------------------------------|--------------|-------------------------------|
| controller-runtime                  | v0.22.2      | Kubernetes 控制器框架         |
| client-go                           | 对应 K8s 版本| Kubernetes 客户端             |
| apimachinery                        | 对应 K8s 版本| Kubernetes 类型和工具         |
| zap                                 | 最新         | 结构化日志                    |
| gotestsum                           | 最新         | 测试工具                      |
| golangci-lint                       | 最新         | 代码检查                      |

---

## 7. 配置项

### 7.1 命令行参数

**文件**: `cmd/agent-sandbox-controller/main.go`

| 参数                         | 类型    | 默认值   | 说明                                    |
|------------------------------|---------|----------|-----------------------------------------|
| `--metrics-bind-address`     | string  | `:8080`  | Prometheus metrics 端点地址             |
| `--health-probe-bind-address`| string  | `:8081`  | 健康检查端点地址 (/healthz, /readyz)   |
| `--leader-elect`             | bool    | `false`  | 启用 Leader Election（多副本部署时需要）|
| `--extensions`               | bool    | `false`  | 启用扩展控制器 (SandboxClaim, SandboxWarmPool) |
| `--zap-*`                    | 多种    | -        | Zap logger 配置（通过 flag 绑定）       |

### 7.2 环境变量

项目使用 `controller-runtime` 的默认环境变量：

| 环境变量          | 说明                                |
|-------------------|-------------------------------------|
| `KUBECONFIG`      | Kubernetes 配置文件路径（可选）     |
| 任意 K8s 认证环境 | 如 `GOOGLE_APPLICATION_CREDENTIALS` |

### 7.3 Sandbox CRD 配置

**文件**: `api/v1alpha1/sandbox_types.go`

```yaml
apiVersion: agents.x-k8s.io/v1alpha1
kind: Sandbox
metadata:
  name: example-sandbox
  namespace: default
spec:
  # 副本数：仅支持 0 或 1
  replicas: 1

  # 自动关闭时间（可选）
  shutdownTime: "2025-12-31T23:59:59Z"

  # Pod 模板
  podTemplate:
    metadata:
      labels:
        app: my-app
      annotations:
        my-annotation: value
    spec:
      containers:
      - name: main
        image: ubuntu:22.04
        command: ["/bin/bash", "-c", "sleep infinity"]

  # 持久化存储声明模板（可选）
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

### 7.4 常量配置

**文件**: `controllers/sandbox_controller.go:44-48`

```go
const (
    sandboxLabel                = "agents.x-k8s.io/sandbox-name-hash"
    SanboxPodNameAnnotation     = "agents.x-k8s.io/pod-name"
    sandboxControllerFieldOwner = "sandbox-controller"
)
```

### 7.5 RBAC 权限

**文件**: `controllers/sandbox_controller.go:66-70`

控制器需要以下权限：

```yaml
# Sandbox CRD
- apiGroups: ["agents.x-k8s.io"]
  resources: ["sandboxes", "sandboxes/status"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]

# Core Resources
- apiGroups: [""]
  resources: ["pods", "services", "persistentvolumeclaims"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

---

## 8. 扩展架构

### 8.1 SandboxClaim 流程

```mermaid
sequenceDiagram
    participant User
    participant SandboxClaim
    participant SandboxTemplate
    participant Sandbox
    participant Pod

    User->>SandboxClaim: 创建 SandboxClaim
    SandboxClaim->>SandboxTemplate: 引用 templateRef
    SandboxTemplate-->>SandboxClaim: 返回模板定义
    SandboxClaim->>Sandbox: 从模板创建 Sandbox
    Sandbox->>Pod: 创建 Pod
    Pod-->>Sandbox: 状态更新
    Sandbox-->>SandboxClaim: 状态传播
    SandboxClaim-->>User: 更新 status.sandbox.name
```

### 8.2 SandboxWarmPool 流程

```mermaid
flowchart LR
    WarmPool[SandboxWarmPool] -->|定义| Template[SandboxTemplate]
    WarmPool -->|预创建| Sandbox1[Sandbox-1]
    WarmPool -->|预创建| Sandbox2[Sandbox-2]
    WarmPool -->|预创建| Sandbox3[Sandbox-3]

    User[用户] -->|Claim| SandboxClaim[SandboxClaim]
    SandboxClaim -->|分配| Sandbox1

    WarmPool -->|补充| Sandbox4[Sandbox-4]

    style WarmPool fill:#ff9999
    style Sandbox1 fill:#99ff99
```

---

## 9. 关键设计模式

### 9.1 名称哈希机制

**文件**: `controllers/sandbox_controller.go:236-244`

```go
func NameHash(objectName string) string {
    h := fnv.New32a()
    h.Write([]byte(objectName))
    hashValue := h.Sum32()
    return fmt.Sprintf("%08x", hashValue)
}
```

- **目的**: 解决 Kubernetes 标签值长度限制（63 字符）
- **算法**: FNV-1a 32-bit 哈希
- **输出**: 8 字符十六进制字符串（如 `a5b3c2d1`）
- **用途**: 标签 `agents.x-k8s.io/sandbox-name-hash={hash}`

### 9.2 Owner Reference 模式

- Pod、Service、PVC 都设置 Sandbox 为 OwnerReference
- 确保删除 Sandbox 时自动级联删除子资源
- 通过 `ctrl.SetControllerReference()` 实现

### 9.3 Field Owner 模式

- 使用 Server-Side Apply 与 Field Owner: `"sandbox-controller"`
- 避免与其他控制器的字段冲突
- 支持多控制器协作场景

---

## 10. 总结

agent-sandbox 采用标准的 Kubernetes Operator 架构，具有以下特点：

1. **清晰的模块划分**: Core + Extensions 分层设计
2. **标准的 CRD 模式**: 遵循 Kubernetes API 约定
3. **无状态控制器**: 所有状态存储在 Kubernetes API Server
4. **可扩展性**: 通过 extensions 支持高级功能
5. **容器运行时无关**: 支持 runc/gVisor/Kata Containers
6. **完善的测试**: 单元测试 + E2E 测试框架

主要调用链：
- **启动**: `main()` → `NewManager()` → `SetupWithManager()` → `Start()`
- **核心 Reconcile**: `Reconcile()` → `reconcileChildResources()` → `reconcilePod()/reconcileService()/reconcilePVCs()`
- **过期处理**: `checkSandboxExpiry()` → `handleSandboxExpiry()`

关键文件：
- `cmd/agent-sandbox-controller/main.go` - 程序入口
- `controllers/sandbox_controller.go` - 核心控制器逻辑
- `api/v1alpha1/sandbox_types.go` - Sandbox CRD 定义
