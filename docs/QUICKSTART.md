# Veil Protocol — Developer Quickstart & API Guide

## 1. Prerequisites

- **Node.js** `>= 20` (`node -v`)
- **Gno toolchain** (`gno` and `gnokey` built from `gnolang/gno` tag `v1.8.0-rc.1`) for local GnoVM testing and Onyx deployment.

## 2. Public npm Quickstart (External Project)

```bash
mkdir my-veil-app && cd my-veil-app
npm init -y
npm install @veil-zk/sdk@0.1.0
npm install -D @veil-zk/cli@0.1.0 @veil-zk/mcp@0.1.0

# 1. Check environment & Onyx RPC
npx veil doctor --json

# 2. Pull bundled multiplier artifacts (SHA-256 verified)
npx veil circuits pull multiplier --out ./mult --json

# 3. Generate a fresh proof from a new witness
echo '{"a":"7","b":"13"}' > input.json
npx veil prove --wasm ./mult/multiplier.wasm --zkey ./mult/multiplier_final.zkey --input ./input.json --out-proof ./proof.json --out-public ./public.json --json

# 4. Cryptographically verify locally
npx veil verify --vk ./mult/verification_key.json --proof ./proof.json --public ./public.json --json

# 5. Generate a Gno verifier realm importing groth16/v2
npx veil generate ./mult/verification_key.json --out ./ver --pkgpath "gno.land/r/my_namespace/ver" --json

# 6. Run proof-specific GnoVM tests
npx veil test --dir ./ver --proof ./proof.json --public ./public.json --json

# 7. Prepare deployment command (dry-run)
npx veil deploy ./ver --pkgpath "gno.land/r/my_namespace/ver" --dry-run --json
```

## 3. Source-Based Repository Tests

```bash
cd sdk && npm ci && npm run build && npm test
node --test ./packages/cli/test/cli.test.mjs ./packages/mcp/test/mcp.test.mjs
node ./scripts/external-acceptance.mjs
```

## 4. Compatibility Matrix

| Component | Supported | Notes |
| --- | --- | --- |
| Proof System | Groth16 | PLONK / FFLONK rejected |
| Curve | BN254 (`bn128`) | Uses Gno native `crypto/bn254` |
| Public Inputs | `0..64` | Bounded by `groth16.MaxPublicInputs` |
| Semaphore | `v4.13.0` | Deployed in `semaphore/v2` and `veil_vote/v3` |
| Gno Release | `v1.8.0-rc.1` | Onyx (`onyx-1`) compatible |
