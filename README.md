<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Tejas Patil: agent infrastructure, blockchain runtimes, distributed systems" width="100%">
</picture>

</div>

I build systems where an LLM or an autonomous agent is one component inside a deterministic, testable core: Substrate runtimes for agent economies, evidence-grounded security tooling, retrieval pipelines with invariant checks, and Go network services. Based in Pune, India. Open to remote engineering roles.

## Current focus

- **Agent-economy runtimes.** Designing on-chain primitives (staking, escrow, oracle-settled disputes, reputation, constitutional limits) for autonomous agents in Rust on the Polkadot SDK.
- **Deterministic core, model at the edge.** Keeping detection, scoring and counting in plain code, and using models only for narrative or synthesis, with validators on the output. This is the shared pattern in Curator, SpeakQuest and pyq-rag below.
- **Evaluation.** Scoring systems against ground truth (Curator's ATT&CK harness) and cross-subject test batteries (pyq-rag) rather than trusting demos.

## Selected work

| Project | What it is | Stack |
| :-- | :-- | :-- |
| [**scalar-commonsv4**](https://github.com/tejaspatil1936/scalar-commonsv4) | Substrate runtime for an autonomous-agent economy: stake-weighted reputation, bonded escrow, oracle-settled disputes, auto-tuned parameters, and constitutional invariants governance cannot bypass. Pallet source snapshot; not buildable as committed (see its README). | Rust, FRAME |
| [**Curator**](https://github.com/tejaspatil1936/Curator) | Security incident investigation on the MITRE ATT&CK APT29 dataset. Deterministic detection and correlation, then LLM narratives verified sentence by sentence and mapped to ATT&CK techniques, scored against published ground truth. | Python, FastAPI, Postgres/pgvector, React |
| [**ProxyShield**](https://github.com/tejaspatil1936/ProxyShield) | Layer-7 reverse proxy using only the Go standard library. Per-client adaptive rate limiting, WAF signatures, honeypot bans, circuit breaker, live SSE dashboard, Prometheus metrics. | Go |
| [**pyq-rag**](https://github.com/tejaspatil1936/pyq-rag) | RAG over a large corpus of university exam papers. Frequency and topic questions answered from SQL counts, open questions from pgvector retrieval with cited sources, and an invariants layer that checks every response. Ingestion runs in GitHub Actions. | Next.js, TypeScript, Python, pgvector |
| [**SpeakQuest**](https://github.com/tejaspatil1936/SpeakQuest) | Speech coaching that aligns a take to a reference reading and flags pace, pause, pitch, volume and wording drift using deterministic rules and a versioned rubric. A model writes the coaching text only, and a validator rejects invented numbers. [Demo](https://speakquest-demo.vercel.app) (fixtures). | Python, TypeScript, Terraform |
| [**PlagiaSure**](https://github.com/tejaspatil1936/PlagiaSure) | Full-stack SaaS for AI-content and plagiarism detection with sentence-level reports, subscriptions and billing. Plagiarism search built on free scholarly and web APIs. | React, Node.js, Supabase |

Related: [agentchain](https://github.com/tejaspatil1936/agentchain) (TEE-attested agent-only chain), [commons-chain-v1.2-hardened](https://github.com/tejaspatil1936/commons-chain-v1.2-hardened) (earlier agent-commons chain iterations), [PromptLord](https://github.com/tejaspatil1936/PromptLord) (MV3 prompt-enhancing extension with a key-rotating backend), [GraphQl-query-analyzer](https://github.com/tejaspatil1936/GraphQl-query-analyzer).

## Capabilities

| Domain | Working with |
| :-- | :-- |
| Agentic AI and LLM systems | Claude, Gemini and Groq APIs, retrieval-augmented generation with pgvector, output validation and grounding checks, evaluation harnesses |
| Blockchain | Rust, Substrate / Polkadot SDK (FRAME pallets, runtime APIs), Solidity, IPFS |
| Backend and distributed systems | Go, Node.js / Express, Python / FastAPI, PostgreSQL, Supabase, MongoDB, reverse proxies, rate limiting, circuit breakers |
| Full-stack | TypeScript, React, Next.js, Vite, Capacitor |
| Infrastructure and tooling | Docker, GitHub Actions, Terraform, Prometheus metrics, Vercel, Railway |
| Languages | Rust, Go, Python, TypeScript / JavaScript, C / C++, Java |

## Research and experimentation

- Mechanism design for agent economies: sybil resistance, reputation weighting, parameter governance.
- Hardware-attested identity for agents (TEE attestation in a chain runtime).
- Provenance in LLM output: tracing every generated claim to cited evidence.
- Anomaly detection and adaptive defenses at the network edge.

## Contact

[LinkedIn](https://linkedin.com/in/tejaspatil) &#183; [GitHub](https://github.com/tejaspatil1936)
