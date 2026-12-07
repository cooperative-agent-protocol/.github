<p align="center">
  <img src="https://raw.githubusercontent.com/cooperative-agent-protocol/.github/main/profile/assets/cap-logo.png" alt="Cooperative Agent Protocol logo" width="112" />
</p>

<h1 align="center">Cooperative Agent Protocol (CAP)</h1>

<p align="center">
  <strong>Open protocol specification, mechanized spatial authority kernel, and conformance suite for cooperative autonomous machine agents.</strong>
</p>

CAP defines transport-neutral communication semantics and formally verified spatial mutual exclusion between a Site Agent and Machine Agents operating shared physical workspaces. It separates untrusted advisory reasoning (such as LLM planning and dialogue) from a small, mechanically verified **Custodial Spatial Authority Kernel (RFC-0004)**.

## What CAP v2 Provides

- **Core Protocol & Domain Schemas (`cap-spec`)**: Protocol Buffers for manifests, work orders, heartbeats, structured agent dialogue, entity descriptors, and `AuthorityFrame` messages.
- **Mechanized Spatial Safety (`RFC-0004`)**: Custodial spatial authority (`bound` vs. physical stopping envelope `occ`), per-cell counted attestations, post-freeze absence witnesses, and journal-loss epoch recovery — proved for unbounded fleet sizes in **Z3 SMT** (264 obligations) and **Lean 4** (`CapAuthority`, zero `sorry`).
- **Shape-Pose Sieve & Active Witness (`cap-reference`)**: $\mathcal{O}(|G|\log|G|)$ FFT free-space correlation certificates merging multi-scan/multi-observer LiDAR rays as a CRDT, paired with Adjoint-FFT + submodular `AuthorityRefusal` viewpoint planning.
- **Conformance Verification (`cap-conformance`)**: Automated pytest conformance suites covering L1 runtime lifecycles, L2 RFC-0004 spatial authority & witness handovers, and L3 dialogue/RBAC/mTLS security.

## Repositories

| Repository | Status | Role |
| --- | --- | --- |
| [`cap-spec`](https://github.com/cooperative-agent-protocol/cap-spec) | **Active (CAP v2)** | Protocol Buffers, RFC-0004 specification, Lean 4 proofs (`formal/lean/`), and Z3 inductive/real-time checkers (`formal/smt/`). |
| [`cap-reference`](https://github.com/cooperative-agent-protocol/cap-reference) | **Active (CAP v2)** | Reference Python SDK (`cap_sdk`), `cap_sdk.authority` (`kernel`, `node`, `sieve`, `witness`), gRPC runtime, and security modules. |
| [`cap-conformance`](https://github.com/cooperative-agent-protocol/cap-conformance) | **Active (CAP v2)** | L1/L2/L3 protocol and RFC-0004 Spatial Authority conformance test suite (`cap_conformance`). |
| [`cap-coordination-kit`](https://github.com/cooperative-agent-protocol/cap-coordination-kit) | *Archived (v1 / RFC-0003)* | Historical zone-reservation and typed-handover reproduction package; superseded by `cap_sdk.authority` (RFC-0004). |
| [`cap-bench`](https://github.com/cooperative-agent-protocol/cap-bench) | *Archived (v1 / RFC-0003)* | Historical offline kinematic reproduction harness for v1 zone-reservation experiments; superseded by `cap-conformance`. |

## License

All repositories are released under the Apache License 2.0.
