### Basit Shaikh

I build things that check other things. Mostly deterministic validation — a rule fires or it doesn't, and every finding points at the record that caused it.

Right now that means **agent guardrails**: an AI agent that can issue a refund or cancel an order needs a boundary that cannot be talked out of a refusal.

---

### What's here

**[agent-guard](https://github.com/ThrexeL/agent-guard)** — A deterministic authorisation boundary for AI agents that act on the world. One action in, one verdict out. Nine rules covering authorisation, evidence, entitlement, spend and prompt injection; every finding traceable to a rule and a record. No model in the decision path.

**[nhai-dpr-validator](https://github.com/ThrexeL/nhai-dpr-validator)** — Cross-document validator for NHAI highway DPRs. Flags contradictions between design documents, with a rule ID, a page and a cell value for every finding. Sixteen rules. Built for NHAI Hackathon 8.0.

**[MiMi](https://github.com/ThrexeL/MiMi)** — Dynamic Island-style overlay for Windows 11: media, agent activity, approvals and system HUDs. C# / .NET / WPF.

**[OpenCool](https://github.com/ThrexeL/OpenCool)** — Open-source, local-only CPU cooling and hardware monitoring for Windows.

**[Support Policy Auditor](https://agensi.io/skills/support-policy-auditor)** — An Agensi skill that audits a live AI customer-support agent against the brand's own policy pages. 75 questions, every wrong answer traced to the page it should have matched. USD 19.

---

### How I work

Rules over opinions. If a check cannot show you the line it read, it is not a check.

`Python` · `C#` · `.NET` · `WPF` · `TypeScript` · `DuckDB` · `LLM tooling`