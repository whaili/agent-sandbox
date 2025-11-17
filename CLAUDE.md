# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

agent-sandbox is a Kubernetes SIG Apps project that provides a `Sandbox` CRD and controller for managing isolated, stateful, singleton workloads (ideal for AI agent runtimes, development environments, and similar use cases). It's built using Go 1.24.4 and controller-runtime v0.22.2.

- **Module:** `sigs.k8s.io/agent-sandbox`
- **API Group:** `agents.x-k8s.io/v1alpha1`
- **Core Resource:** `Sandbox` (provides stable identity, persistent storage, and lifecycle management)

## Common Commands

### Build
```bash
make build              # Builds bin/manager
go build -o bin/manager cmd/agent-sandbox-controller/main.go
```

### Testing
```bash
make test-unit          # Run unit tests (uses gotestsum, generates JUnit XML)
make test-e2e           # Run end-to-end tests (requires Kubernetes cluster)
```

### Code Generation
```bash
go generate ./...       # Generate CRDs, RBAC, and DeepCopy methods
make fix-go-generate    # Same as above, via dev/tools script
```

### Linting
```bash
make lint-go            # Run golangci-lint
```

### Local Development
```bash
make deploy-kind        # Create KIND cluster + deploy controller
                        # - Creates cluster named "agent-sandbox"
                        # - Generates bin/KUBECONFIG
                        # - Pushes images with kind.local/ prefix
                        # - Deploys controller to cluster

make delete-kind        # Delete the KIND cluster
```

### Other
```bash
make toc-update         # Update table of contents in docs
make toc-verify         # Verify TOC is up to date
make all               # Run fix-go-generate, build, lint-go, test-unit, toc-verify
```

## Architecture Overview

### Controller Pattern
The project follows the standard Kubernetes Operator pattern with a reconciliation loop. The `SandboxReconciler` (controllers/sandbox_controller.go) watches `Sandbox` resources and reconciles the cluster state by managing Pods, Services, and PersistentVolumeClaims.

**Key reconciliation responsibilities:**
1. Create/update Pod from `spec.podTemplate`
2. Create headless Service (ClusterIP: None) for stable DNS identity
3. Create PersistentVolumeClaims from `spec.volumeClaimTemplates`
4. Update status conditions and ServiceFQDN
5. Handle hibernation (replicas=0 deletes pod but keeps PVCs)
6. Handle scheduled deletion via `spec.shutdownTime`

### Resource Labeling & Selection
- Uses FNV-1a hash of sandbox name for labels: `agents.x-k8s.io/sandbox-name-hash`
- Controller uses this label to find owned Pods and Services
- Owner references ensure cascading deletion

### Status Management
- Tracks `Ready` condition based on Pod and Service readiness
- Computes ServiceFQDN: `{name}.{namespace}.svc.cluster.local`
- Updates replica count and label selector

### Extensions Architecture
The project has an optional extensions module (`extensions/`) that provides:
- **SandboxTemplate:** Reusable templates for creating Sandboxes
- **SandboxClaim:** Request sandboxes from templates (abstraction layer)
- **SandboxWarmPool:** Manage pools of pre-warmed sandboxes for fast allocation

Extensions are enabled via `--extensions` flag on the controller.

## Code Structure

### Core Packages
- **api/v1alpha1/**: Sandbox CRD definition
  - `sandbox_types.go`: Core types (Sandbox, SandboxSpec, SandboxStatus)
  - API uses PodTemplate (not corev1.PodTemplateSpec) with custom metadata handling

- **controllers/**: Main reconciliation logic
  - `sandbox_controller.go`: SandboxReconciler implementation
  - Key functions: `Reconcile()`, `reconcilePod()`, `reconcileService()`, `reconcilePVCs()`
  - RBAC markers define required permissions

- **cmd/agent-sandbox-controller/**: Main entry point
  - `main.go`: Controller setup with leader election, metrics, health probes
  - Flags: `--metrics-bind-address`, `--health-probe-bind-address`, `--leader-elect`, `--extensions`

- **extensions/**: Optional extensions
  - `api/v1alpha1/`: Extension CRD definitions
  - `controllers/`: Extension controllers

### Testing Structure
- **Unit tests:** `*_test.go` files alongside source code
- **E2E tests:** `test/e2e/`
  - `basic_test.go`: Basic sandbox creation/validation
  - `shutdown_test.go`: Scheduled deletion functionality
  - `replicas_test.go`: Scaling (0 or 1 replicas)
  - `framework/`: Custom testing framework with `TestContext`, predicates, and client helpers

### Development Tools
Python-based scripts in `dev/tools/`:
- `create-kind-cluster`: Set up local development cluster
- `deploy-to-kube`: Deploy controller to cluster
- `test-unit`, `test-e2e`: Run tests
- `lint-go`: Run linters
- `release`: Create releases
- `fix-go-generate`: Run code generation

## Important Patterns & Conventions

### Sandbox Spec Constraints
- `spec.replicas`: Only 0 or 1 allowed (validated via kubebuilder markers)
- Replicas defaults to 1 if not specified
- Setting replicas=0 enables "hibernation" (pod deleted, PVCs retained)

### Field Owner Pattern
- Controller uses `sandboxControllerFieldOwner = "sandbox-controller"` for Server-Side Apply
- Ensures controller owns specific fields without conflicts

### Condition Management
- Uses standard `metav1.Condition` for status
- `SandboxConditionReady` indicates overall readiness
- Computed based on Pod status, Service existence, and reconciliation errors

### Name Hashing
- Function `NameHash(objectName string) string` creates FNV-1a hash
- Used for label values to avoid name length restrictions
- Critical for label-based selection of child resources

### Scheduled Deletion
- `spec.shutdownTime` accepts RFC3339 timestamp
- Reconciler checks expiry and requeues with appropriate delay
- Past timestamps trigger immediate deletion

## Key Files to Understand

1. **api/v1alpha1/sandbox_types.go** - Understand the Sandbox resource structure
2. **controllers/sandbox_controller.go** - Core reconciliation logic
3. **cmd/agent-sandbox-controller/main.go** - Controller initialization and setup
4. **test/e2e/framework/** - Testing utilities and patterns used throughout e2e tests
5. **Makefile** - Build and development workflow

## Container Runtime Considerations

The project is designed to support various container runtimes for enhanced isolation:
- **gVisor**: Provides kernel isolation for untrusted workloads
- **Kata Containers**: VM-based isolation with strong security boundaries
- Users select runtime via Pod annotations/runtimeClassName

## Release Process

Releases are managed via `.goreleaser.yaml`:
- Creates GitHub releases with `manifest.yaml` and `extensions.yaml`
- Images published to `registry.k8s.io/agent-sandbox/`
- Releases are created as drafts for manual verification
- Use: `make release TAG=vX.Y.Z`

## Code Architecture
The detailed project understanding documents are organized into five parts under the `docs/claude/` directory:  
- 01-overview.md – Project Overview (directories, responsibilities, build/run methods, external dependencies, newcomer reading order)  
- 02-entrypoint.md – Program Entry & Startup Flow (entry functions, CLI commands, initialization and startup sequence)  
- 03-callchains.md – Core Call Chains (function call tree, key logic explanations, main sequence diagram)  
- 04-modules.md – Module Dependencies & Data Flow (module relationships, data structures, request/response processing, APIs)  
- 05-architecture.md – System Architecture (overall structure, startup flow, key call chains, module dependencies, external systems, configuration)  
When answering any questions related to source code structure, module relationships, or execution flow, **always refer to these five documents first**, and include file paths and function names for clarity.

## Reply Guidelines
- Always reference **file path + function name** when explaining code.
- Use **Mermaid diagrams** for flows, call chains, and module dependencies.
- If context is missing, ask explicitly which files to `/add`.
- Never hallucinate non-existing functions or files.
- Always reply in **Chinese**

## Excluded Paths
- vendor/
- build/
- dist/
- .git/
- third_party/
