# Ratchapong Chonkhiri

**Applied Cryptography & Post-Quantum Security Engineering**
`Rust` · `Python` · `NIST PQC (FIPS 203/204/205)` · `STARKs / FRI` · `Threshold Lattice Cryptography` · `CBOM (CycloneDX v1.6)`

---

### Flagship Cryptography Repositories

| Repository | Stack | Focus & Verified Highlights | CI |
| :--- | :--- | :--- | :---: |
| [**`pq-stark-agg`**](https://github.com/frowed4312/pq-stark-agg) | Pure Rust (Zero-Dep) | 128-bit DEEP-STARK / $\mathbb{F}_{p^2}$-FRI prover over Goldilocks ($p = 2^{64} - 2^{32} + 1$), Radix-2 NTT ($2^{16}$ in 2.61 ms), 16-bit PoW grinding & genuine WOTS+ aggregation (Verify 3.2–5.4 ms) | [![CI](https://github.com/frowed4312/pq-stark-agg/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/pq-stark-agg/actions/workflows/ci.yml) |
| [**`threshold-ml-dsa`**](https://github.com/frowed4312/threshold-ml-dsa) | Pure Rust (Zero-Dep) | $t$-of-$n$ Threshold ML-DSA-44 (NIST FIPS 204): RSS (no Lagrange blow-up), Discrete Gaussian masking ($D_{\mathbb{Z},\sigma/\sqrt{t}}$), Identifiable Abort & exact 1,312 B / 2,420 B wire encoding (2-of-3: 3.82 ms; 3-of-5: 11.53 ms) | [![CI](https://github.com/frowed4312/threshold-ml-dsa/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/threshold-ml-dsa/actions/workflows/ci.yml) |
| [**`pq-zk-onchain-verifier`**](https://github.com/frowed4312/pq-zk-onchain-verifier) | Solidity 0.8.24 · Foundry · Slither | Gas-optimized on-chain WOTS+ / XMSS post-quantum verifier & stateful PQ smart account with bitmapped OTS replay protection, Foundry gas profiling & Slither static analysis CI | [![CI](https://github.com/frowed4312/pq-zk-onchain-verifier/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/pq-zk-onchain-verifier/actions/workflows/ci.yml) |
| [**`cbom-pqc-discovery`**](https://github.com/frowed4312/cbom-pqc-discovery) | Python · Docker · OpenSSL 3.5 | Multi-layer cryptographic discovery (AST/JS), 5-tier active OpenSSL 3.5 PQC policy probing, canonical cross-tool deduplication & CycloneDX v1.6 CBOM export | [![CI](https://github.com/frowed4312/cbom-pqc-discovery/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/cbom-pqc-discovery/actions/workflows/ci.yml) |
| [**`pqc-identity-sim`**](https://github.com/frowed4312/pqc-identity-sim) | Python · NIST FIPS 204 | Post-quantum Digital Identity migration simulator: Ed25519 → ML-DSA-65 / Hybrid 4-layer VP overhead, ISO/IEC 18004 QR v40 capacity proof & 2-tier Resource-Aware Crypto-Agility policy engine | [![CI](https://github.com/frowed4312/pqc-identity-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/pqc-identity-sim/actions/workflows/ci.yml) |

---

### Core Focus Areas
- **Post-Quantum Cryptography:** NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), Hybrid TLS 1.3, Crypto-Agility, CBOM (CycloneDX v1.6)
- **Zero-Knowledge & Lattice MPC:** Transparent STARKs / FRI over extension fields, WOTS+ signature aggregation, Threshold Lattice Signatures (NIST MPTC)
- **Protocol & Implementation Security:** Constant-time primitives, memory zeroization, negative forgery suites, static/mobile reverse engineering (`Ghidra`, `JADX`, `Frida`, `Wireshark`)
