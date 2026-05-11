## Context

The enclz webapp currently has hand-rolled x402 test servers (`test/x402-server/index.js`) that accept a non-standard `X-PAYLOAD` header with just a `tx_sig`. Real x402 gateways (pay.sh, Anchora Markets) require `X-PAYMENT` with a full base64-encoded signed Solana transaction. The mock servers exist only on the `feat/x402-proxy-endpoint` branch and have never been merged.

Rather than fixing these in-tree, we're building a standalone reference project (`enclz/mock-x402`) that demonstrates correct x402 integration with pay.sh. This project will be publicly reusable — anyone building an x402-gated API can use it as a template.

pay.sh (`@solana/pay`, installed via npm) provides:
- `pay server start provider.yml` — runs an x402/MPP payment gateway
- Sandbox mode (`--sandbox`) — ephemeral localnet, no real funds
- Mainnet mode (`--mainnet`) — real USDC settlement on Solana mainnet

## Goals / Non-Goals

**Goals:**
- Standalone Node.js project, separate from enclz/webapp
- Fastify upstream server with one free endpoint (`GET /api/health`) and one paid endpoint (`POST /api/random`)
- pay.sh gateway configured via `provider.yml` gating the paid endpoint
- Dual-mode: sandbox (localnet, no funds) and devnet (real USDC on Solana devnet)
- Dockerfile + docker-compose.yml for containerized deployment
- Clear, well-documented example suitable as a public reference

**Non-Goals:**
- Integration with enclz/webapp or the Enclz on-chain program
- Production mainnet deployment (devnet is the "live" mode)
- Authentication on the upstream (pay.sh manages payment, upstream is trust-based behind the gateway)
- CI/CD pipeline setup
- Multiple paid endpoints (one is sufficient as a template)

## Decisions

### Standalone repository over in-tree test fix

**Decision:** Create a new `enclz/mock-x402` repo rather than fixing test servers inside `enclz/webapp`.

**Rationale:** The user wants a reusable reference implementation, not a test fixture. A standalone project is more discoverable, has no dependency on the enclz/webapp codebase, and can evolve independently. The existing `test/x402-server/` code on the feature branch will be removed as part of the x402-proxy-endpoint cleanup.

### Fastify over Express for upstream

**Decision:** Use Fastify for the mock upstream server.

**Rationale:** Consistent with the enclz/webapp backend stack. Fastify's plugin model and schema validation are useful for a reference project that others may extend. The upstream is intentionally simple (two endpoints) so the framework choice is not load-bearing.

### Sandbox + Devnet dual mode

**Decision:** Provide two provider specs — `provider.yml` (sandbox) and `provider.devnet.yml` (devnet) — rather than a single config with env-var toggles.

**Rationale:** The two modes have fundamentally different operator configs (`localnet` vs `mainnet` network, different RPC URLs, different recipient wallets). Separate files make the difference explicit and serve as documentation. The sandbox mode is the default (no setup required); devnet requires the user to configure a funded wallet.

**Devnet caveat:** pay.sh docs only document `localnet` and `mainnet` as `operator.network` values. To target devnet, we set `operator.network: mainnet` and override `rpc_url` to a devnet RPC endpoint. If pay.sh rejects this configuration at runtime, we fall back to sandbox-only with a note that mainnet-ready configuration is provided.

### Docker Compose over single Dockerfile

**Decision:** Provide both — a `docker-compose.yml` for local development (separate upstream + gateway containers) and a `Dockerfile` that bundles both into a single container for simple deployment.

**Rationale:** Compose is the natural dev workflow (rebuild upstream without touching gateway, cleaner process separation). The single Dockerfile serves as a one-command deployment target for platforms that expect a single container.

### provider.yml over PAY.md

**Decision:** Use `provider.yml` (the YAML format consumed by `pay server start`) rather than `PAY.md` (the catalog entry format used by `pay skills`).

**Rationale:** `PAY.md` is for publishing providers to the pay.sh registry. `provider.yml` is the runtime gateway config. This project demonstrates running a gateway, not publishing a skill.

## Risks / Trade-offs

- **pay.sh devnet support** — pay.sh may not support devnet RPC (docs only mention localnet/mainnet). Mitigation: test early, fall back to sandbox-only if needed, document mainnet-readiness.
- **`@solana/pay` npm availability** — the CLI is distributed via npm and may have platform-specific binary issues. Mitigation: Docker image provides a consistent Linux environment; document native installation alternatives (Homebrew, source build).
- **Sandbox behavior divergence** — sandbox mode may differ from real gateway behavior in edge cases. Mitigation: devnet mode covers the gap for payment verification; sandbox is positioned as a quick-start convenience.
