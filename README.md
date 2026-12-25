### Mohamed Ahmed Elbereir

**Forward Deployed AI Engineer** · Bahrain (GCC & Remote)  
Bilingual (Arabic / English) engineer shipping production AI inside live enterprise constraints: governed Rust multi-agent runtimes, ERP/banking/tax rails, CPU-first voice control, and CUDA inference.

| Proof Point | Measured Outcome |
|---|---|
| **Enterprise ERP Copilot & MCP** | **-72%** ERP support issues · 16 read-only OAuth 2.0 MCP tools ([deskpilot](https://github.com/mdad-elec/deskpilot), [erpnext-mcp-native](https://github.com/mdad-elec/erpnext-mcp-native)) |
| **Governed Multi-Agent Runtime (Rust)** | **40+ crates · 5,000+ commits · ~4,600+ tests** · **~5x faster** finance & fulfillment ops (KFH, Tap, ZATCA Phase 2) |
| **Upstream CUDA & Inference PRs** | **+5.8% bit-exact speedup** on RTX 3090 + KV-cache conversation slots across 3 merged PRs in [zephel01/Abyss](https://github.com/zephel01/Abyss/pulls?q=is%3Apr+author%3Amdad-elec+is%3Amerged) |
| **National-Scale Delivery** | **8.1M+ students** reached on UNICEF Sudan's offline-first Learning Passport with Microsoft |

---

#### Selected Open Source & Upstream Work

- **[deskpilot](https://github.com/mdad-elec/deskpilot)** — In-Desk guided AI copilot for ERPNext grounded in live ERP records and SOPs, driving users across screens with contextual walkthroughs (sanitized from a production rollout that cut ERP support issues by 72%).
- **[erpnext-mcp-native](https://github.com/mdad-elec/erpnext-mcp-native)** — In-process Model Context Protocol server for Frappe/ERPNext (v16) exposing 16 read-only tools over OAuth 2.0 and API-key auth with structured telemetry.
- **[voice-line](https://github.com/mdad-elec/voice-line)** — Local-first, CPU-only WebRTC voice orchestrator driving Claude Code, Codex, OpenCode, and Antigravity from phone or browser (`0/10` echo self-interrupts vs. `10/10` for LiveKit Agents and Pipecat, `0.47s` median barge-in stop).  
  *Benchmark write-up:* [Why voice agents cut themselves off when they hear their own voice, and a CPU-only fix](https://dev.to/mohamedahmed_elbereir_c8e/why-voice-agents-cut-themselves-off-when-they-hear-their-own-voice-and-a-cpu-only-fix-41dj)
- **Upstream CUDA & Inference Contributions ([zephel01/Abyss](https://github.com/zephel01/Abyss))** — Merged [PR #84](https://github.com/zephel01/Abyss/pull/84) (fused DeepSeek V4.1 mHC column reads into one CUDA launch, `+5.8%` bit-exact on RTX 3090), [PR #86](https://github.com/zephel01/Abyss/pull/86) (multi-turn conversation KV-cache slots), and [PR #87](https://github.com/zephel01/Abyss/pull/87) (clean recovery on token-truncated DSML tool calls).

#### Production Focus

- **Governed Agent Runtimes:** Rust multi-agent orchestration, fail-closed human approval gates, ACP v1 / MCP / AG-UI boundaries, append-only audit ledgers.
- **Regulated Enterprise & GCC Rails:** ERPNext / Frappe, Saudi ZATCA Phase 2 e-invoicing, KFH B2B payments (643 POP codes across 6 countries), Tap payments, Aramex / DHL / 3PL WMS webhooks.
- **Deterministic Bilingual AI (Arabic / English):** Publishing and verification pipelines ([soutalumma.net](https://soutalumma.net) — Whisper back-transcription + gazetteer checks blocking 64/117 hallucinated datelines), CAMeL-BERT NER ([Acacia Pulse](https://www.linkedin.com/feed/update/urn:li:activity:7382656311361961984/) with MIT Media Lab).

---

[Portfolio](https://mdad-elec.github.io) · [LinkedIn](https://linkedin.com/in/mohamedahmed-elbereir) · [DEV.to](https://dev.to/mohamedahmed_elbereir_c8e) · [mdad.alwathig@gmail.com](mailto:mdad.alwathig@gmail.com)
