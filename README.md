### Mohamed Ahmed Elbereir

**Forward Deployed AI Engineer (Technical Lead)** · Bahrain (GCC & Remote)  
Bilingual (Arabic / English) player-coach engineer architecting production AI systems from the runtime/kernel layer up, coaching cross-functional teams onto custom agents, and owning regulated enterprise rollouts through executive sign-off.

| Ownership Pillar | Verified Outcome |
|---|---|
| **In-House ERP & Agent Enablement** | **-72%** ERP support issues · Replaced external ERP consultants via ETL + AI migration assistant (**98.2%** item accuracy across 5,169 invoices; **99%** PO API success) · Coached IT, Design & R&D teams onto custom agents |
| **Governed Agent Runtime & Reliability** | **40+ Rust crates · 5,000+ commits · ~4,600+ tests** · **~5x faster** finance & logistics ops · Security incident containment, IDOR/idempotency hardening & 26-container AWS regional migration |
| **Systems & Inference Depth** | **+5.8% bit-exact speedup** on RTX 3090 + KV-cache conversation slots across 3 merged PRs in [zephel01/Abyss](https://github.com/zephel01/Abyss/pulls?q=is%3Apr+author%3Amdad-elec+is%3Amerged) · Local 131K-context LLM serving · `0/10` echo self-interrupts in [voice-line](https://github.com/mdad-elec/voice-line) |
| **National-Scale Team Leadership** | Led 6-person technical team shipping UNICEF Sudan's offline-first Learning Passport with Microsoft to **8.1M+ students** |

---

#### Selected Open Source & Upstream Work

- **[deskpilot](https://github.com/mdad-elec/deskpilot)** — In-Desk guided AI copilot for ERPNext grounded in live ERP records and SOPs, driving users across screens with contextual walkthroughs (sanitized from a production rollout that cut ERP support issues by 72%).
- **[erpnext-mcp-native](https://github.com/mdad-elec/erpnext-mcp-native)** — In-process Model Context Protocol server for Frappe/ERPNext (v16) exposing 16 read-only tools over OAuth 2.0 and API-key auth with structured telemetry.
- **[voice-line](https://github.com/mdad-elec/voice-line)** — Local-first, CPU-only WebRTC voice orchestrator driving Claude Code, Codex, OpenCode, and Antigravity from phone or browser (`0/10` echo self-interrupts vs. `10/10` for LiveKit Agents and Pipecat, `0.47s` median barge-in stop).  
  *Benchmark write-up:* [Why voice agents cut themselves off when they hear their own voice, and a CPU-only fix](https://dev.to/mohamedahmed_elbereir_c8e/why-voice-agents-cut-themselves-off-when-they-hear-their-own-voice-and-a-cpu-only-fix-41dj)
- **Upstream CUDA & Inference Contributions ([zephel01/Abyss](https://github.com/zephel01/Abyss))** — Merged [PR #84](https://github.com/zephel01/Abyss/pull/84) (fused DeepSeek V4.1 mHC column reads into one CUDA launch, `+5.8%` bit-exact on RTX 3090), [PR #86](https://github.com/zephel01/Abyss/pull/86) (multi-turn conversation KV-cache slots), and [PR #87](https://github.com/zephel01/Abyss/pull/87) (clean recovery on token-truncated DSML tool calls).

#### Three Production Focus Areas

- **Governed Agent Runtimes & Local Inference:** Rust multi-agent orchestration, fail-closed human approval gates, ACP v1 / MCP / AG-UI boundaries, append-only audit ledgers, and local 131K-context serving (`Qwen4-35B-A3B`).
- **Enterprise Rollout, Security & GCC Rails:** ERPNext v16 / Frappe, ERP-integrated e-commerce & idempotent checkout hardening, KFH live B2B settlement, Tap payments, Saudi ZATCA Phase 2 integration, Aramex / DHL / 3PL WMS, PLM (RabbitMQ / Speckle / Cognito), and security incident hardening.
- **Cross-Functional Enablement & Bilingual AI:** Coaching IT, Design, and R&D 3D/media teams on custom agent workflows, IT RACI / hiring standards, deterministic bilingual publishing gates ([soutalumma.net](https://soutalumma.net) — `64/117` hallucinated datelines blocked), and Arabic NLP ([Acacia Pulse](https://www.linkedin.com/feed/update/urn:li:activity:7382656311361961984/) with MIT Media Lab).

---

[Portfolio](https://mdad-elec.github.io) · [LinkedIn](https://linkedin.com/in/mohamedahmed-elbereir) · [DEV.to](https://dev.to/mohamedahmed_elbereir_c8e) · [mdad.alwathig@gmail.com](mailto:mdad.alwathig@gmail.com)
