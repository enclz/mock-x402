## Why

The enclz webapp currently has hand-rolled x402 test servers (`test/x402-server/`) that implement a non-standard version of the x402 protocol — they accept `X-PAYLOAD` with just a `tx_sig` instead of `X-PAYMENT` with a full signed Solana transaction. This means tests pass against incorrect mocks but fail against real x402 gateways. Rather than fixing these in-tree, we're creating a standalone reference project (`enclz/mock-x402`) that demonstrates correct x402 integration using the official Solana Foundation + Google Cloud `pay.sh` gateway, with both sandbox and live devnet settlement modes. This serves as a public, reusable example for anyone building x402-gated APIs.

## What Changes

- Set up the `enclz/mock-x402` standalone repository
- **New**: Fastify upstream server with `GET /api/health` (free) and `POST /api/random` (paid via x402)
- **New**: pay.sh `provider.yml` spec gating the paid endpoint behind HTTP 402 challenges
- **New**: `provider.devnet.yml` for live devnet USDC settlement
- **New**: `Dockerfile` and `docker-compose.yml` for containerized deployment
- **New**: `README.md` with quick-start instructions for both sandbox and devnet modes

## Capabilities

### New Capabilities
- `mock-x402-server`: Standalone reference project demonstrating a Fastify API gated behind pay.sh x402 payments, with sandbox (no real funds) and devnet (real USDC) settlement modes, packaged for Docker deployment.

### Modified Capabilities
- *(none — this is a new standalone project, not a modification to existing webapp capabilities)*

## Impact

- This repository: `enclz/mock-x402` (no changes to other enclz projects)
- Dependency: `@solana/pay` npm package (provides `pay` CLI for gateway)
- Dependency: `fastify` for the upstream mock server
- Devnet mode requires a funded Solana devnet wallet with USDC
