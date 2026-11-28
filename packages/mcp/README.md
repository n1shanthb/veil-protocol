# @veil-zk/mcp

Local stdio MCP server for Veil Protocol on Gno.land (`onyx-1`).

## Usage
```bash
npx -y @veil-zk/mcp@0.1.0
```

## Tools (10)
- `veil_capabilities` — Supported proof systems, curves, and core package paths
- `veil_circuits` — Supported BN254 Groth16 circuits and setup provenance
- `veil_network_status` — Live Onyx testnet (`onyx-1`) block height and version
- `veil_registry_list` — Live verifier records from `veil_registry/v1`
- `veil_deploy_plan` — Dry-run `gnokey maketx addpkg` deployment command
- `veil_deployment_status` — Fail-closed `vm/qfile` package activation check (`ACTIVE | NOT_FOUND | UNAVAILABLE | UNKNOWN`)
- `veil_inspect_vk` — Full Groth16/BN254 verification key validation
- `veil_generate_verifier` — Generate Gno verifier realm source
- `veil_encode_gno` — EIP-197 Gno hex encoding for proof and public inputs
- `veil_verify_proof` — Cryptographic Groth16 proof verification via `snarkjs`
