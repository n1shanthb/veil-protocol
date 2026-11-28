# @veil-zk/cli

Command-line interface (`veil`) for Veil Protocol on Gno.land (`onyx-1`).

## Installation
```bash
npm install -D @veil-zk/cli@0.1.0
```

## Commands
- `veil doctor [--json]` — Check Node, `gno`, `gnokey`, and Onyx RPC
- `veil init <dir> [--pkgpath <path>] [--force]` — Initialize a Gno verifier project
- `veil circuits [list|pull multiplier --out <dir>] [--force] [--json]` — List circuits or pull SHA-256 verified `multiplier` artifacts
- `veil prove --wasm <wasm> --zkey <zkey> --input <input.json> [--out-proof proof.json] [--out-public public.json] [--force] [--json]` — Generate a Groth16 proof
- `veil inspect <vk.json> [--json]` — Validate snarkjs Groth16/BN254 verification key
- `veil generate <vk.json> --out <dir> --pkgpath <path> [--force] [--json]` — Generate Gno verifier realm (`groth16/v2`)
- `veil encode --vk <vk.json> --proof <proof.json> --public <public.json> [--json]` — Validate and encode to EIP-197 Gno hex
- `veil verify --vk <vk.json> --proof <proof.json> --public <public.json> [--json]` — Cryptographically verify locally via `snarkjs`
- `veil test --dir <dir> [--proof <proof.json> --public <public.json>] [--json]` — Run isolated GnoVM tests
- `veil deploy <dir> --pkgpath <path> [--dry-run] [--json]` — Prepare `gnokey maketx addpkg` deployment plan
- `veil network [--json]` — Query live Onyx RPC `/status`
- `veil registry [--json]` — Query live `veil_registry/v1` records
- `veil skills [install|list|update|remove]` — Manage the `use-veil` Agent Skill
- `veil setup agent --client <claude|cursor|codex|gemini|antigravity>` — Output MCP client configuration snippet
