# Ratchapong Chonkhiri

**Applied Cryptography, Security Automation & AI Workflow Engineering**
`Python` · `Rust` · `C` · `NIST PQC (FIPS 203/204/205)` · `STARKs / FRI` · `CBOM (CycloneDX v1.6)` · `Local LLM / RAG` · `Docker`

---

### AI, Automation & Security Tooling Repositories

| Repository | Stack | Focus & Verified Highlights | CI |
| :--- | :--- | :--- | :---: |
| [**`local-llm-task-agent`**](https://github.com/frowed4312/local-llm-task-agent) | Python · SQLite · Ollama · Docker | Local multi-agent planner/worker CLI with schema-constrained planning, bounded tool calling, SQLite vector RAG (lexical + local neural embeddings), citation enforcement & persistent session memory (100% local & free) | [![CI](https://github.com/frowed4312/local-llm-task-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/local-llm-task-agent/actions/workflows/ci.yml) |
| [**`cbom-pqc-discovery`**](https://github.com/frowed4312/cbom-pqc-discovery) | Python · Docker · JSON Schema · OpenSSL 3.5 | Multi-layer cryptographic discovery (AST/JS), 5-tier active OpenSSL 3.5 PQC policy probing, canonical cross-tool deduplication & JSON Schema-validated CycloneDX v1.6 CBOM export | [![CI](https://github.com/frowed4312/cbom-pqc-discovery/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/cbom-pqc-discovery/actions/workflows/ci.yml) |
| [**`sec-osint-scanner`**](https://github.com/frowed4312/sec-osint-scanner) | Python · Rust · C · Nmap | Allowlisted concurrent target discovery with DNS pinning, native Rust/C TCP workers, Nmap XML service parsing, safe HTTPS metadata extraction & optional BYOK Shodan/VirusTotal adapters | [![CI](https://github.com/frowed4312/sec-osint-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/sec-osint-scanner/actions/workflows/ci.yml) |
| [**`anomaly-detection-pipeline`**](https://github.com/frowed4312/anomaly-detection-pipeline) | Python · scikit-learn · PyTorch · pandas | Anti-leakage time-series sensor & KDD network intrusion benchmark comparing Robust Z-score, Isolation Forest & PyTorch Autoencoder with validation F1 threshold tuning & ROC/PR plots | [![CI](https://github.com/frowed4312/anomaly-detection-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/anomaly-detection-pipeline/actions/workflows/ci.yml) |

---

### Flagship Cryptography & Post-Quantum Repositories

| Repository | Stack | Focus & Verified Highlights | CI |
| :--- | :--- | :--- | :---: |
| [**`pq-stark-agg`**](https://github.com/frowed4312/pq-stark-agg) | Pure Rust (Zero-Dep) | 128-bit DEEP-STARK / $\mathbb{F}_{p^2}$-FRI prover over Goldilocks ($p = 2^{64} - 2^{32} + 1$), Radix-2 NTT ($2^{16}$ in 2.61 ms), 16-bit PoW grinding & genuine WOTS+ aggregation (Verify 3.2–5.4 ms) | [![CI](https://github.com/frowed4312/pq-stark-agg/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/pq-stark-agg/actions/workflows/ci.yml) |
| [**`threshold-ml-dsa`**](https://github.com/frowed4312/threshold-ml-dsa) | Pure Rust (Zero-Dep) | $t$-of-$n$ Threshold ML-DSA-44 (NIST FIPS 204): RSS (no Lagrange blow-up), Discrete Gaussian masking ($D_{\mathbb{Z},\sigma/\sqrt{t}}$), Identifiable Abort & exact 1,312 B / 2,420 B wire encoding (2-of-3: 3.82 ms; 3-of-5: 11.53 ms) | [![CI](https://github.com/frowed4312/threshold-ml-dsa/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/threshold-ml-dsa/actions/workflows/ci.yml) |
| [**`pq-zk-onchain-verifier`**](https://github.com/frowed4312/pq-zk-onchain-verifier) | Solidity 0.8.24 · Foundry · Slither | Gas-optimized on-chain WOTS+ / XMSS post-quantum verifier & stateful PQ smart account with bitmapped OTS replay protection, Foundry gas profiling & Slither static analysis CI | [![CI](https://github.com/frowed4312/pq-zk-onchain-verifier/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/pq-zk-onchain-verifier/actions/workflows/ci.yml) |
| [**`pqc-identity-sim`**](https://github.com/frowed4312/pqc-identity-sim) | Python · NIST FIPS 204 | Post-quantum Digital Identity migration simulator: Ed25519 → ML-DSA-65 / Hybrid 4-layer VP overhead, ISO/IEC 18004 QR v40 capacity proof & 2-tier Resource-Aware Crypto-Agility policy engine | [![CI](https://github.com/frowed4312/pqc-identity-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/frowed4312/pqc-identity-sim/actions/workflows/ci.yml) |

---

### Core Focus Areas
- **AI Workflows & Automation Pipelines:** Multi-agent planner/worker systems, tool calling, vector RAG (SQLite), Dockerized reproducible pipelines, GitHub Actions CI/CD, and data/ML anomaly detection
- **Security Tooling & Discovery:** Allowlisted network/OSINT automation (Python, Rust, C, Nmap), CBOM discovery & CycloneDX v1.6 JSON Schema validation, static/mobile reverse engineering (`Ghidra`, `JADX`, `Frida`, `Wireshark`)
- **Post-Quantum Cryptography & ZK:** NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), Transparent STARKs / FRI, WOTS+ aggregation, Threshold Lattice Signatures (NIST MPTC)
