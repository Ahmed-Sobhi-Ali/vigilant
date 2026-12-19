<div align="center">

<img src="assets/vigilant-banner.png" width="100%" alt="Vigilant — Security-Focused OCI Container Runtime" />

# Vigilant

**Run. Observe. Understand. Protect.**

A rootless-first Linux container runtime written in Rust, designed to combine OCI workload execution, kernel-level observability, and evidence-driven security hardening.

[![Rust](https://img.shields.io/badge/Rust-Systems%20Programming-18181B?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Linux](https://img.shields.io/badge/Linux-Kernel-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.kernel.org/)
[![OCI](https://img.shields.io/badge/OCI-Target%20Specification-334155?style=flat-square)](https://github.com/opencontainers/runtime-spec)
[![eBPF](https://img.shields.io/badge/eBPF-Observability%20Target-0891B2?style=flat-square)](https://ebpf.io/)
![Status](https://img.shields.io/badge/Status-Early%20Development-D97706?style=flat-square)

[Overview](#overview) · [Architecture](#architecture) · [Behavioral profiling](#behavioral-profiling) · [Getting started](#getting-started) · [Roadmap](#roadmap) · [Contributing](#contributing)

</div>

---

## Overview

Vigilant is an independent systems engineering project targeting the low-level container execution layer on Linux.

Container isolation defines what a workload *can* do. Understanding what that workload actually does is a separate problem. Vigilant brings these two concerns into a single, deliberately focused runtime design: execute a workload with explicit isolation and security settings, observe its kernel-level behavior, and use that evidence to help establish a tighter, reviewable security profile.

The project targets the [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec), with rootless execution as a first-class design requirement and an optional eBPF-based observation component.

**The design goal: make workload behavior actionable at the runtime boundary.**

> [!IMPORTANT]
> **Development status:** Vigilant is in its initial development phase. The architecture and capabilities documented here are implementation targets, not completed functionality or claims of OCI conformance, measured performance, or production security. The initial Rust project is not an operational container runtime.

## Core capabilities

| Capability | Design scope |
| :--- | :--- |
| **OCI execution** | Container configuration, lifecycle operations, process state and deterministic cleanup. |
| **Rootless isolation** | Linux namespaces, user and group ID mappings, root filesystem and delegated cgroups v2. |
| **Security controls** | Linux capabilities, no-new-privileges and OCI seccomp policies applied at workload initialization. |
| **Kernel observability** | Optional eBPF-based syscall recording and process attribution scoped to individual workloads. |
| **Security profiling** | Generate an exportable candidate seccomp configuration from recorded behavior for operator review and testing. |

All five capabilities are planned. The first release prioritizes a correct execution path and minimal syscall profiling. Richer file and network observability can follow after the core foundation is verified.

## Architecture

Vigilant is designed around two runtime responsibilities: execution and observation. The OCI executable owns container lifecycle and isolation. An optional host-side service owns kernel telemetry and behavioral profiling.

```mermaid
flowchart TB
    C["OCI client / CLI"]
    B["OCI bundle<br/>config.json + rootfs"]

    subgraph RUNTIME["VIGILANT · EXECUTION"]
        R["vigilant<br/>OCI lifecycle and state"]
        I["Container initialization<br/>Namespaces · mounts · cgroups<br/>Capabilities · seccomp"]
        R --> I
    end

    subgraph OBSERVER["OPTIONAL HOST OBSERVATION"]
        D["vigilantd<br/>eBPF session management"]
        P["Syscall recorder<br/>Workload attribution"]
        G["Seccomp candidate generator"]
        D --> P --> G
    end

    W["Container workload"]
    K["Linux kernel"]
    A["Operator-reviewed seccomp configuration"]

    C --> R
    B --> R
    R <-->|"Authorized local IPC"| D
    I -->|"Configure and execute"| W
    I -->|"Apply isolation"| K
    W -->|"System calls"| K
    K -->|"Kernel events"| D
    G --> A
    A -.->|"Apply on subsequent creation"| B

    classDef client fill:#182432,stroke:#64748b,color:#f1f5f9
    classDef runtime fill:#132d4a,stroke:#3b82f6,color:#e0f2fe
    classDef security fill:#123d3c,stroke:#2dd4bf,color:#ccfbf1
    classDef kernel fill:#242c39,stroke:#94a3b8,color:#f1f5f9
    classDef profile fill:#40311b,stroke:#f59e0b,color:#fef3c7
    class C,B,W client
    class R,I runtime
    class D,P,G security
    class K kernel
    class A profile
```

*Proposed architecture. Ordinary execution does not depend on the optional observer. A requested recording session must fail visibly if observation cannot be established.*

### Component responsibilities

| Component | Responsibility |
| :--- | :--- |
| **OCI runtime** | Parse and validate configuration, manage state, dispatch lifecycle operations and recover from partial failures. |
| **Container initialization** | Configure Linux isolation and process constraints, synchronize startup and execute the configured application. |
| **Host observer** | Manage eBPF instrumentation, authorize observation sessions, record events and associate them with verified workload identities. |
| **Security profiler** | Normalize observed syscalls by architecture, account for recording completeness and export a candidate OCI seccomp configuration. |

The initial repository is a single Rust package. The optional observer and eBPF programs will be separated into additional crates only when their implementation warrants independent build or execution boundaries.

### Execution lifecycle

```mermaid
sequenceDiagram
    actor Client as OCI client
    participant Runtime as Vigilant
    participant Init as Container init
    participant Kernel as Linux kernel

    Client->>Runtime: create (ID, bundle)
    Runtime->>Runtime: Validate config and reserve identity
    Runtime->>Init: Spawn and synchronize initialization
    Init->>Kernel: Configure isolation and process constraints
    Init-->>Runtime: Ready, waiting for start
    Runtime-->>Client: Created

    Client->>Runtime: start (ID)
    Runtime->>Init: Release start barrier
    Init->>Kernel: Execute workload

    Client->>Runtime: kill (ID, signal)
    Runtime->>Kernel: Signal verified container process
    Client->>Runtime: delete (ID)
    Runtime->>Runtime: Verify stopped state and clean owned resources
```

The lifecycle above is illustrative. Correct ordering, process identity verification, OCI state transitions and rollback semantics are explicit implementation requirements.

## Behavioral profiling

Vigilant's differentiating feature is a focused profiling workflow for generating workload-specific seccomp configurations.

Instead of assuming a generic policy fits every application, the observer will record syscall usage during representative test workloads and produce a portable configuration candidate. The output is intended for review and integration into the OCI `linux.seccomp` configuration, not an opaque proprietary policy language.

```mermaid
flowchart LR
    R["Run<br/>Controlled test workload"] --> O["Observe<br/>Record syscalls"]
    O --> G["Generate<br/>Candidate policy"]
    G --> V["Review<br/>Test and approve"]
    V -->|"Approved"| E["Enforce<br/>New container"]
    V -.->|"Coverage gaps"| O

    classDef runtime fill:#132d4a,stroke:#3b82f6,color:#e0f2fe
    classDef security fill:#123d3c,stroke:#2dd4bf,color:#ccfbf1
    classDef review fill:#40311b,stroke:#f59e0b,color:#fef3c7
    class R,O runtime
    class G,E security
    class V review
```

### Intended developer workflow

The following commands illustrate the proposed interface. They are not implemented in the initial scaffold.

```bash
# Start a recording session before application execution
vigilant profile record --bundle ./bundle --id web-01

# Generate a reviewable seccomp configuration candidate
vigilant profile generate web-01 --output seccomp.json
```

After reviewing and testing the resulting configuration, the operator can integrate it into an OCI bundle before creating a new container.

Recording startup, steady-state behavior, error handling and shutdown matters. A successful recording is not proof of complete coverage: rare application paths may remain unseen, event loss may affect the data, and recorded activity is not necessarily safe activity.

**Observation informs policy. It does not automatically authorize behavior.** Vigilant will not silently turn recorded activity into an enforced security profile or automatically relax administrator-defined constraints.

## Engineering principles

- **Correctness before features.** Predictable lifecycle transitions, explicit failures, safe cleanup and testable security invariants take precedence over feature breadth.
- **Rootless by design.** Unprivileged execution is a primary target. Unsupported host configurations must fail explicitly rather than silently weaken isolation.
- **Separation of privilege.** Host-side kernel instrumentation is isolated from the execution component and must be optional, authenticated and limited to necessary privileges.
- **Interoperability over reinvention.** Use OCI configuration and established Linux security mechanisms rather than inventing a container ecosystem.
- **Minimal operational footprint.** No mandatory database, external control plane, dashboard or orchestration layer.
- **Measured engineering.** Compatibility, startup latency, resource usage and observation overhead will be evaluated with reproducible tests and benchmarks before any performance or reliability claims are made.

## Technology stack

| Layer | Technology | Status |
| :--- | :--- | :--- |
| Core implementation | Rust | Selected |
| Build system | Cargo | Selected |
| Target platform | Linux | Selected |
| Runtime interface | OCI Runtime Specification | Target |
| Process and filesystem isolation | Linux namespaces, mounts | Planned |
| Resource management | cgroups v2 | Planned |
| Security mechanisms | Seccomp, Linux capabilities | Planned |
| Kernel observability | eBPF (Aya proposed) | Planned |
| Local IPC | Unix domain sockets | Proposed |
| Validation | Rust tests, Linux VM integration, OCI conformance | Planned |

Third-party crates will be introduced as implementation needs justify them. Supported distributions, minimum kernel version, architectures and host prerequisites will be documented against tested configurations.

## Getting started

### Development prerequisites

- A Linux development environment.
- Git.
- Rust and Cargo supporting the 2024 edition.

Clone the repository using the SSH or HTTPS URL on its GitHub page. From the repository root:

```bash
cargo check
cargo build
cargo run
cargo test
```

These commands build and execute the initial Rust package only; they do not create containers or load eBPF programs. Future privileged integration testing should use a dedicated, disposable Linux VM.

### Repository structure

```text
vigilant/
├── assets/
│   └── vigilant-banner.png
├── docs/
├── src/
│   └── main.rs
├── tests/
├── Cargo.toml
├── README.md
├── SECURITY.md
└── CONTRIBUTING.md
```

*Initial repository layout. Empty directories may not appear in Git until they contain tracked files. Runtime and security modules will be added incrementally rather than creating an empty multi-crate architecture upfront.*

## Roadmap

The project follows a dependency-driven roadmap, with each phase verified before subsequent features are built.

- [ ] **Runtime foundation** — OCI configuration, process initialization, lifecycle state and resource ownership.
- [ ] **Isolation** — namespaces, root filesystem, mount configuration, cgroups v2 and rootless UID/GID mappings.
- [ ] **OCI lifecycle and security** — create, start, state, kill and delete; capabilities, seccomp and failure recovery.
- [ ] **Kernel observability** — optional eBPF service, reliable syscall attribution, event recording and loss accounting.
- [ ] **Security profiling** — portable seccomp candidate export, explicit review and representative workload validation.
- [ ] **Release readiness** — OCI conformance, supported-host matrix, isolation tests, security review, resource benchmarks and developer documentation.

### Non-goals

Vigilant is not a Docker Engine replacement, image registry, container build system, scheduler, Kubernetes alternative, SIEM or general threat-detection platform. Automated anomaly detection and dynamic BPF LSM enforcement are not part of the initial release.

## Security and reliability

A container runtime operates at a high-trust boundary between userspace and the Linux kernel. Vigilant's implementation will treat configuration, mount paths, lifecycle state, process identity and privileged IPC as security-sensitive inputs.

- Failed initialization must be explicit and must not silently disable requested security constraints.
- The optional eBPF observer may require host-level privileges and suitable kernel configuration; rootless execution does not imply unprivileged host instrumentation.
- Workload attribution, local IPC authorization and observation data access must be scoped and validated.
- Incomplete recordings must be identified, and policy generation must not silently override existing security restrictions.
- Security-sensitive operations require targeted negative tests and failure-path coverage.

Vigilant makes no production security assurance at its present stage. Please see [SECURITY.md](SECURITY.md) for private reporting guidance. Do not publish sensitive vulnerability details or workload data in public issues.

## Contributing

Vigilant is an independent engineering project. Technical design discussions, architecture feedback and non-security bug reports are welcome.

Before implementing a substantial change, discuss the motivation, scope, security implications and expected validation. Keep contributions focused and include tests and reproducible verification steps when relevant.

See [CONTRIBUTING.md](CONTRIBUTING.md). Code contributions should follow the project's finalized licensing and contribution terms.

## Project stewardship

| Name | Role |
| :--- | :--- |
| **[Ahmed Sobhi](https://github.com/Ahmed-Sobhi-Ali)** | Creator & Maintainer |

Vigilant is being developed as a focused, independent Linux systems engineering project.

## License

Vigilant is intended to become an open-source project. Licensing terms are currently being finalized. No software license or redistribution permission is granted by this README; a definitive license and contribution policy will be published before broad code contributions are accepted.

---

<div align="center">

**VIGILANT**

Run. Observe. Understand. Protect.

Created by Ahmed Sobhi

</div>
