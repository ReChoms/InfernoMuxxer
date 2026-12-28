# Project Log - infernoMuxxer

## 2026-12-28 (Session 2)

### Progress
- Documented **v4 Architecture: Global Edge PoPs (Programmable Edge)** in `project_architecture.md` (pushing TLS, WAF/DDoS, and stateless/edge-cached auth out to global PoPs while keeping GPU queuing, KV-cache routing, and batching in the regional VPC; noting v1 is still built first).
- Drafted and refined **3.1.2 (`[2]` Authentication & Tier Lookup)** (`auth_tier_lookup.cpp` / `auth_tier_lookup.hpp`) in `project_architecture.md`:
  - **3.1.2.1 (`Why Authenticate at the Edge?`):** Added early `401`/`403` rejection, tier-aware traffic control, tenant attribution, and backend GPU decoupling inside the private VPC.
  - **3.1.2.2 (`Where Auth Can Live`):** Added a comparison table (hot-path latency, pros, cons/tradeoffs, and when to use) for In-Process at Edge, Per-Backend GPU Auth, Sidecar Proxy (Service Mesh / mTLS), and External Auth Service (`ext_authz`).
  - **3.1.2.3 (`API Keys vs. JWTs`):** Added a comparison table, the GitHub PAT vs. boarding-pass mental model, and Salt vs. Pepper (`HMAC-SHA256(pepper, api_key)` with runtime `IMX_KEY_PEPPER` stored outside the DB). **Decided Option A** (in-memory `HMAC-SHA256` API keys behind an `AuthProvider` interface) for v1.
  - **3.1.2.4 (`Priority Tiers & Caller Metadata`):** Renamed from `Tier & Metadata Resolution` and added the 3-model comparison table (`Workload-Based`, `Plan-Based`, `Separated`).
  - Added directional wiring (`<- [1]`, `-> [3]`, `-> [11]`, `<- [10] / config`, and v2 `-> [v2-C]`), `Open Questions & Evaluation (3.1.2)`, `Engineering Questions & Decisions (3.1.2)`, and `Self-Check Questions (3.1.2)`.

### Next Steps
- **3.1.2.4 (`Priority Tiers & Caller Metadata`):** Evaluate and decide between `Workload-Based`, `Plan-Based`, and `Separated (tier + priority)` for `AuthContext`, and finalize **3.1.2**.
- Design and document **3.1.3 (`[3]` Edge Validation & Tracing)** (`edge_validation_tracing.cpp` / `edge_validation_tracing.hpp`).
- Continue through **3.1.4 (`[4]` Endpoint & Protocol Layer)** and **3.1.5 (`[5]` Response & Error Contract)**.

## 2026-12-28

### Progress
- Reviewed, corrected, and finalized section **3.1.1 (`[1]` Public Edge Listener)** in `project_architecture.md`:
  - **Technical & conceptual fixes:** Clarified TLS identity proof (certificate + private-key `CertificateVerify` signature), TCP as a byte stream with flow control (`rwnd`) and congestion control (`cwnd`), ALPN handshake negotiation (`h2` vs. `http/1.1`), and `AEAD` tamper-detection tags.
  - **Readability & formatting:** Paired beginner-friendly explanations with exact technical terms (`ECDHE`, `AES-GCM` / `ChaCha20-Poly1305`, `AEAD`), wrapped the HTTP request example in a fenced code block, and fixed typos.
  - **Guardrails:** Added HTTP header read timeout (Slowloris protection) and per-stream `RST_STREAM` cancellation for HTTP/2 alongside HTTP/1.1 TCP disconnect detection.
  - **Decisions & review:** Added `Engineering Questions & Decisions (3.1.1)` and `Self-Check Questions (3.1.1)` with collapsible answers.
  - **Wiring & diagrams:** Updated `public_edge_listener.cpp`/`.hpp` connections with diagram IDs (`<-> Client`, `-> [2] auth_tier_lookup.hpp`, `-> [11] metrics_store.hpp`, `<- config`) and synced the v1, v2, and v3 Mermaid overview diagrams (`Client <--> Edge` and `Edge -.-> Metrics`).

### Next Steps
- Design and document **3.1.2 (`[2]` Authentication & Tier Lookup)** (`auth_tier_lookup.cpp` / `auth_tier_lookup.hpp`), choosing between in-memory SHA-256 API key lookup, JWT verification, or hybrid.
- Continue through the remaining Public Data Plane API layers (`Edge Validation & Tracing`, `Endpoint & Protocol Layer`, `Response & Error Contract`).

## 2026-12-13

### Progress
- Initialized the local Git repository with SHA-256 object format to match GitHub and pushed the initial commit (`README.md`) to `ReChoms/InfernoMuxxer`.
- Planned the remaining 6 architecture sections in `project_architecture.md`: API Contracts & Network Boundaries, Routing State & Load Balancing, Traffic Control (Queuing, Fairness & Cancellation), Dynamic Batching, Failure Modes & Operational Safety, and Implementation & Deployment Blueprint.
- Defined the 5 front-door components of the Public Data Plane API (Public Edge Listener, Authentication & Tier Lookup, Edge Validation & Tracing, Endpoint & Protocol Layer, Response & Error Contract) and clarified how an AI Inference Gateway builds on top of a Reverse Proxy.
- Decided to implement the project in C++ with focused per-layer `.cpp` / `.hpp` modules and explicit directional wiring between files.
- Completed documentation for the first Public Data Plane API module, `Public Edge Listener (TLS Termination)` (`public_edge_listener.cpp` / `public_edge_listener.hpp`), covering:
  - Networking foundations: TCP (packets, ordering, sequence numbers, acknowledgements), TLS 1.3 (identity certificate, encryption, integrity in 1 round trip), and HTTP (method, path, headers, body, HTTP/1.1 vs. HTTP/2).
  - Public HTTPS edge port isolation from the private Control Plane port.
  - ALPN protocol negotiation (HTTP/2 concurrent multiplexed streams over one TCP connection, with HTTP/1.1 compatibility fallback).
  - Client-side safety guardrails (TLS handshake timeout and client disconnect detection so GPUs stop wasting compute).

### Next Steps
- Design and document `Authentication & Tier Lookup layer` (`auth_tier_lookup.cpp` / `auth_tier_lookup.hpp`), choosing between in-memory SHA-256 API key lookup and JWT verification.
- Continue through the remaining Public Data Plane API layers (`Edge Validation & Tracing`, `Endpoint & Protocol Layer`, `Response & Error Contract`).
