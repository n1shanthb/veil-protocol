# VEIL PROTOCOL

**Prove everything. Reveal nothing.**

Zero-Knowledge Developer Infrastructure for **Gno.land** (`onyx-1`).

[![Veil Protocol CI](https://github.com/n1shanthb/veil-protocol/actions/workflows/ci.yml/badge.svg)](https://github.com/n1shanthb/veil-protocol/actions/runs/46146086260)
[![Distribution Acceptance](https://github.com/n1shanthb/veil-protocol/actions/workflows/distribution-acceptance.yml/badge.svg)](https://github.com/n1shanthb/veil-protocol/actions/runs/46146086219)
[![npm @veil-zk/sdk](https://img.shields.io/npm/v/%40veil-zk%2Fsdk?label=%40veil-zk%2Fsdk)](https://www.npmjs.com/package/@veil-zk/sdk)
[![npm @veil-zk/cli](https://img.shields.io/npm/v/%40veil-zk%2Fcli?label=%40veil-zk%2Fcli)](https://www.npmjs.com/package/@veil-zk/cli)
[![npm @veil-zk/mcp](https://img.shields.io/npm/v/%40veil-zk%2Fmcp?label=%40veil-zk%2Fmcp)](https://www.npmjs.com/package/@veil-zk/mcp)

- **Veil Studio:** https://veil-zk-protocol.vercel.app
- **Documentation:** https://veil-zk-protocol.vercel.app/docs
- **CLI, SDK & Agent Integrations:** https://veil-zk-protocol.vercel.app/docs/integrations
- **v0.1.0 Release:** https://github.com/n1shanthb/veil-protocol/releases/tag/v0.1.0

---

## Ecosystem Architecture

| Component | Category | Description |
|---|---|---|
| **Veil Core** (`groth16/v2`) | Infrastructure | Native Groth16/BN254 pairing verification in Gno (`crypto/bn254`). |
| **Veil Primitives** (`semaphore/v2`) | Infrastructure | Semaphore v4 membership, domain-separated scopes, and atomic nullifiers. |
| **Veil Registry** (`veil_registry/v1`) | Infrastructure | On-chain verifier registration and discovery realm. |
| **Veil Forge** | Developer Tooling | Gno verifier realm generation from compatible snarkjs verification keys. |
| **Veil Studio** | Developer Tooling | Browser-based developer workspace, playground, and network explorer. |
| **Veil SDK** (`@veil-zk/sdk`) | Developer Tooling | TypeScript validation, EIP-197 encoding, proving, and Onyx RPC APIs. |
| **Veil CLI** (`@veil-zk/cli`) | Developer Tooling | Circuit retrieval, proving, verification, code generation, GnoVM testing, and deployment planning. |
| **Veil MCP** (`@veil-zk/mcp`) | Developer Tooling | Ten stdio MCP tools for MCP-compatible coding clients. |
| **Veil Relay** | Infrastructure | Sponsored transaction relayer for `veil_vote/v3` on `onyx-1`. |
| **Veil Vote** (`veil_vote/v3`) | Reference App | Reference application demonstrating anonymous membership-based voting. |

---

## Public npm Installation

```bash
npm install @veil-zk/sdk@0.1.0
npm install -D @veil-zk/cli@0.1.0 @veil-zk/mcp@0.1.0
```

## Developer Quickstart

```bash
npx veil doctor --json
npx veil circuits pull multiplier --out ./mult --json
echo '{"a":"7","b":"13"}' > input.json
npx veil prove --wasm ./mult/multiplier.wasm --zkey ./mult/multiplier_final.zkey --input ./input.json --out-proof ./proof.json --out-public ./public.json --json
npx veil verify --vk ./mult/verification_key.json --proof ./proof.json --public ./public.json --json
npx veil generate ./mult/verification_key.json --out ./ver --pkgpath "gno.land/r/my_namespace/ver" --json
npx veil test --dir ./ver --proof ./proof.json --public ./public.json --json
npx veil deploy ./ver --pkgpath "gno.land/r/my_namespace/ver" --dry-run --json
```

---

## Onyx Deployments (`onyx-1`)

| Component | Package Path | Height |
|---|---|---:|
| Groth16 Core v2 | `gno.land/p/g1c3m9uesphlhmj6fkx6nsh3fvhw8apqyjwyhe04/groth16/v2` | 1426060 |
| Semaphore Primitives v2 | `gno.land/p/g1c3m9uesphlhmj6fkx6nsh3fvhw8apqyjwyhe04/semaphore/v2` | 1426645 |
| Veil Vote v3 | `gno.land/r/g1c3m9uesphlhmj6fkx6nsh3fvhw8apqyjwyhe04/veil_vote/v3` | 1445403 |
| Veil Registry v1 | `gno.land/r/g1c3m9uesphlhmj6fkx6nsh3fvhw8apqyjwyhe04/veil_registry/v1` | 1445405 |
| Generated `cubic_check_verifier` | `gno.land/r/g1c3m9uesphlhmj6fkx6nsh3fvhw8apqyjwyhe04/cubic_check_verifier` | 1445406 |

---

## Security Model & Limitations (v0.1.0 Developer Preview)

- Groth16 over BN254 (`bn128`) only, up to 64 public inputs.
- Only `multiplier` (dev-only `pot12` setup) is bundled for offline `veil circuits pull`.
- `veil verify --onchain` is disabled; `veil deploy` defaults to `--dry-run` planning.
- `veil_vote/v3` uses an authorized `RootPublisher`; Poll #1 has a frozen 3-member snapshot.
- Deployed on `onyx-1` testnet only; no independent professional security audit has been performed.

## License

MIT
