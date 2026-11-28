# @veil-zk/sdk

TypeScript SDK for Veil Protocol zero-knowledge verification on Gno.land (`onyx-1`).

## Installation
```bash
npm install @veil-zk/sdk@0.1.0
```

## Exported APIs
- `validateAndConvertVK(vk)` — Validates Groth16/BN254 VK and converts G2 to EIP-197 (`x_imag|x_real|y_imag|y_real`)
- `validateAndConvertProof(proof)` — Validates proof points (`< p`) and encodes EIP-197 hex
- `encodePublicInputs(inputs)` — Validates canonical scalars (`< r`) and encodes 32-byte BE hex
- `generateGnoVerifierSource(pkgPath, conv)` — Generates Gno verifier realm importing `groth16/v2`
- `verifyProofLocal(vk, proof, publicInputs)` — Cryptographic `snarkjs.groth16.verify` + EIP-197 encoding
- `checkPackageActivation(pkgPath, rpcUrl)` — Fail-closed `vm/qfile` activation check
- `queryGnoABCI(rpcUrl, path, data)` / `fetchPaginatedPollCommitmentsAndVerifyRoot(...)` — Onyx RPC & Semaphore snapshot verification
- `Identity`, `Group` — Re-exported from `@semaphore-protocol/{identity,group}`

## Requirements
- Node.js `>= 20.0.0`
