# Mohamed Ahmed Elbereir

**Forward Deployed AI Engineer & Technical Lead** · Manama, Bahrain (GCC & Remote · Arabic / English)

[![Portfolio](https://img.shields.io/badge/Portfolio-mdad--elec.github.io-111418?style=flat-square&logo=safari&logoColor=d49b4b)](https://mdad-elec.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mohamedahmed--elbereir-134a74?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamedahmed-elbereir)
[![DEV.to](https://img.shields.io/badge/Benchmarks-DEV.to-176643?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/mohamedahmed_elbereir_c8e)
[![AWS SAA](https://img.shields.io/badge/AWS-Solutions%20Architect-8c3f14?style=flat-square&logo=amazonwebservices&logoColor=white)](https://www.credly.com/badges/4d95070f-6e4d-4560-ae8a-5d408edf9c33/public_url)

I build production AI systems from the GPU kernel and Rust runtime up, operate heterogeneous on-prem AI compute clusters, and coach cross-functional enterprise teams to run custom agent fleets in-house.

> *The public repositories below are sanitized slices and upstream contributions drawn from a much broader private production estate spanning an enterprise agent fleet, mixed on-prem GPU hardware, and regulated GCC financial/ERP rails.*

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│  FULL-STACK VERTICAL OWNERSHIP                                               │
├──────────────────────────────────────────────────────────────────────────────┤
│  Org & Delivery   · Cross-team agent coaching · IT RACI & hiring · Exec ops  │
│  Enterprise Rails · ERPNext v16 · E-commerce · KFH · Tap · ZATCA · 3PL WMS   │
│  Protocol Seams   · MCP (OAuth 2.0) · ACP v1 · AG-UI/SSE · WebRTC AEC3       │
│  Agent Runtime    · Rust 40+ crates · Fenced leases · Firecracker · Ledger   │
│  Compute & CUDA   · DGX Spark · Jetson Thor · RTX · FEVM · 131K · Abyss PRs  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Live Public Code & Verified Proof

| Artifact | What It Proves | Direct Link |
|---|---|---|
| **Upstream CUDA / Inference PRs** | Fused DeepSeek V4.1 mHC reads (`+5.8%` bit-exact RTX 3090), KV conversation slots, DSML recovery | [PR #84](https://github.com/zephel01/Abyss/pull/84) · [PR #86](https://github.com/zephel01/Abyss/pull/86) · [PR #87](https://github.com/zephel01/Abyss/pull/87) |
| **deskpilot** | In-Desk ERPNext copilot grounded in live records & SOPs (`-72%` ERP support issues in prod) | [mdad-elec/deskpilot](https://github.com/mdad-elec/deskpilot) |
| **erpnext-mcp-native** | In-process Frappe v16 MCP server (16 read tools, OAuth 2.0, native ORM perms, telemetry) | [mdad-elec/erpnext-mcp-native](https://github.com/mdad-elec/erpnext-mcp-native) |
| **voice-line** | CPU-only WebRTC voice control for coding agents (`0/10` echo cutoffs vs `10/10`, `0.47s` stop) | [mdad-elec/voice-line](https://github.com/mdad-elec/voice-line) · [DEV.to](https://dev.to/mohamedahmed_elbereir_c8e/why-voice-agents-cut-themselves-off-when-they-hear-their-own-voice-and-a-cpu-only-fix-41dj) |
| **Deterministic News Pipeline** | Bilingual AR/EN publishing + Whisper back-STT & gazetteer gates (`64/117` hallucinations blocked) | [soutalumma.net](https://soutalumma.net) |
| **UNICEF Sudan Learning Passport** | Led 6-person team with Microsoft shipping offline-first national curriculum to `8.1M+` students | [sudan.learningpassport.org](https://sudan.learningpassport.org) |

### Architecture Deep Dives (Private Production Estate)

- **[Heterogeneous On-Prem AI Compute Cluster & CUDA Path](https://mdad-elec.github.io/#case-compute-cluster)** — Operating DGX Spark, Jetson Thor, RTX 5070 Ti/3090, and FEVM nodes (`131K`-context `Qwen4-35B-A3B`, OpenUSD/Omniverse 3D pipeline, NIM/MCP gateways).
- **[Governed Multi-Agent OS & Enterprise Transformation](https://mdad-elec.github.io/#case-agent-runtime)** — 40+ crate Rust runtime (`~4,600+` tests), Firecracker microVMs over `vsock`, replacing external ERP consultants completely (`98.2%` item accuracy across 5,169 audited invoices), security incident containment, and cross-team agent adoption.

---

[Engineering Dossier](https://mdad-elec.github.io/) · [LinkedIn](https://www.linkedin.com/in/mohamedahmed-elbereir) · [DEV.to](https://dev.to/mohamedahmed_elbereir_c8e) · [mdad.alwathig@gmail.com](mailto:mdad.alwathig@gmail.com)
