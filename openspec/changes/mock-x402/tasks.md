## 1. Project scaffold

- [ ] 1.1 Create `package.json` (`"type": "module"`, `fastify` dependency, npm scripts)
- [ ] 1.2 Add `.gitignore` for `node_modules/`, `.env`, Docker artifacts

## 2. Upstream server

- [ ] 2.1 Create `upstream/server.js` — Fastify on `:3095` with `GET /api/health` (free) and `POST /api/random` (paid)
- [ ] 2.2 Add `npm run upstream` script to start the server standalone

## 3. pay.sh sandbox gateway

- [ ] 3.1 Create `provider.yml` with sandbox config (`operator.network: localnet`, proxy routing to `http://127.0.0.1:3095/`, health endpoint free, random endpoint metered at 0.01 USDC)
- [ ] 3.2 Add `npm run dev` script that starts both upstream (background) and `pay --sandbox server start provider.yml --bind 127.0.0.1:1402`

## 4. Devnet mode

- [ ] 4.1 Create `provider.devnet.yml` with `operator.network: mainnet`, `operator.rpc_url` pointing to Solana devnet, and env-var placeholders for recipient address
- [ ] 4.2 Add `npm run dev:devnet` script for devnet gateway startup
- [ ] 4.3 Verify devnet RPC compatibility with pay.sh — document fallback if unsupported

## 5. Docker deployment

- [ ] 5.1 Create `Dockerfile` — node:22-alpine, install `@solana/pay` globally, bundle upstream + provider.yml, start both services, expose 1402
- [ ] 5.2 Create `docker-compose.yml` — separate `upstream` and `gateway` services
- [ ] 5.3 Add `npm run docker:build` and `npm run docker:run` scripts

## 6. Documentation

- [ ] 6.1 Create `README.md` with prerequisites, quick start (sandbox), devnet setup, Docker instructions, and x402 flow explanation

## 7. Verification

- [ ] 7.1 `npm run dev` starts both services
- [ ] 7.2 `curl http://127.0.0.1:1402/api/health` returns 200 (free endpoint)
- [ ] 7.3 `curl -X POST http://127.0.0.1:1402/api/random` returns 402 with x402 challenge
- [ ] 7.4 `pay --sandbox curl -X POST http://127.0.0.1:1402/api/random` returns 200 with random number
- [ ] 7.5 `docker compose up` works and health endpoint responds
