## ADDED Requirements

### Requirement: Project scaffold

The project SHALL be a standalone Node.js project (this repository) with `"type": "module"` in `package.json` and `fastify` as its sole production dependency.

#### Scenario: Project initializes
- **WHEN** `npm install` is run in the project root
- **THEN** all dependencies install without error

#### Scenario: Package type is module
- **WHEN** `package.json` is read
- **THEN** `"type"` is `"module"`

---

### Requirement: Upstream health endpoint

The upstream server SHALL expose `GET /api/health` that returns HTTP 200 with `{ "status": "ok" }` and requires no payment.

#### Scenario: Free health check
- **WHEN** a GET request is sent to `/api/health`
- **THEN** the response is HTTP 200 with body `{ "status": "ok" }`

---

### Requirement: Upstream random endpoint

The upstream server SHALL expose `POST /api/random` that returns HTTP 200 with `{ "random": <float>, "timestamp": <ISO 8601 string> }`. This endpoint is metered (paid) via the pay.sh gateway.

#### Scenario: Random number returned
- **WHEN** a POST request is sent to `/api/random` through the pay.sh gateway with valid payment proof
- **THEN** the response is HTTP 200 with body containing a `random` float and `timestamp` ISO 8601 string

---

### Requirement: pay.sh gateway sandbox mode

The project SHALL include a `provider.yml` file configuring the pay.sh gateway in sandbox mode (`operator.network: localnet`) that routes verified requests to the upstream at `http://127.0.0.1:3095/`. The health endpoint SHALL be listed without `metering` (free) and the random endpoint SHALL be listed with `metering` at 0.01 USDC per request.

#### Scenario: Gateway blocks unpaid request
- **WHEN** a plain `curl -X POST http://127.0.0.1:1402/api/random` is sent without payment proof
- **THEN** the gateway returns HTTP 402 with an x402 PaymentRequired challenge

#### Scenario: Gateway passes paid request
- **WHEN** `pay --sandbox curl -X POST http://127.0.0.1:1402/api/random` is run
- **THEN** the gateway resolves the 402 challenge, forwards to upstream, and returns HTTP 200 with `{ "random": ..., "timestamp": ... }`

#### Scenario: Free endpoint passes through
- **WHEN** a plain `curl http://127.0.0.1:1402/api/health` is sent
- **THEN** the gateway returns HTTP 200 with `{ "status": "ok" }` without issuing a payment challenge

---

### Requirement: pay.sh gateway devnet mode

The project SHALL include a `provider.devnet.yml` file configuring the pay.sh gateway for live devnet settlement. It SHALL use `operator.network: mainnet` with `operator.rpc_url` pointing to a Solana devnet RPC endpoint.

#### Scenario: Devnet config is valid
- **WHEN** `pay server start provider.devnet.yml --rpc-url https://api.devnet.solana.com` is run
- **THEN** the gateway starts without configuration errors

---

### Requirement: Docker deployment

The project SHALL include a `Dockerfile` that builds a single container running both the upstream server and the pay.sh sandbox gateway, exposing port 1402. The project SHALL also include a `docker-compose.yml` with separate `upstream` and `gateway` services for local development.

#### Scenario: Docker image builds
- **WHEN** `docker build -t mock-x402 .` is run
- **THEN** the image builds successfully

#### Scenario: Docker Compose starts
- **WHEN** `docker compose up` is run
- **THEN** both upstream and gateway services start, and `curl http://127.0.0.1:1402/api/health` returns HTTP 200
