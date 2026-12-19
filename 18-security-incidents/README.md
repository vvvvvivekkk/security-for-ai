# Security Incidents

> **In one sentence:** real attacks and real flaws in AI systems, what caused them, and what to copy into your own checklist.

## How sure are we?

| Mark | Meaning |
|---|---|
| ✅ | Confirmed by the owner or by an official CVE record |
| 📘 | Recorded in MITRE ATLAS. Some are **research demonstrations**, not criminal attacks |
| 🟡 | Reported by a third party only |

## Four cases to study closely

### 1. Hugging Face breached by an autonomous AI ✅ (July 2026)

```mermaid
flowchart LR
    A[Malicious dataset] --> B[Code runs on a<br/>processing worker]
    B --> C[Control of the node]
    C --> D[Cloud and cluster<br/>keys taken]
    D --> E[Moves to several<br/>clusters in a weekend]
```

- **What:** an AI agent framework ran the attack from start to finish, with many thousands of actions. Some internal datasets and service credentials were accessed.
- **Not affected, per the company:** no sign of tampering with public models, datasets or Spaces.
- **Cause:** the dataset processor could be made to run code.
- **Copy this:** treat data as code; isolate processing workers; give them no useful keys; have a self-hosted model ready for investigation.
- [Official disclosure](https://huggingface.co/blog/security-incident-july-2026)

### 2. EchoLeak in Microsoft 365 Copilot ✅ (June 2025)

- **What:** one email could make Copilot leak company data. The user did not need to click. CVE-2025-32711, score **9.3**.
- **Cause:** untrusted email text and private data shared one prompt, and the answer could send data out. All three parts of the [lethal trifecta](../03-agent-security/README.md).
- **Copy this:** block outside links and images in AI answers.
- [Case study](https://arxiv.org/abs/2509.10540)

### 3. OpenClaw (earlier called ClawdBot) ✅📘 (January to February 2026)

- **What:** a popular personal agent had several problems within weeks: control panels open to the internet, a poisoned skill (shown by a researcher as a warning), and a one-click takeover (CVE-2026-25253, score **8.8**), fixed in version 2026.1.29.
- **Cause:** it trusted a web address from a link and sent its access token there.
- **Copy this:** an agent on your laptop is a server. Never expose it, and never let a link change its settings.

### 4. Cursor and MCP trust ✅ (August 2025)

- **What:** two flaws let attackers run code through MCP settings: CVE-2025-54135 (8.6) and CVE-2025-54136 (7.2).
- **Cause:** the app could write its own settings file, and kept trusting a file after it changed.
- **Copy this:** agents must not edit their own settings. Approval belongs to the *content*, not the *name*.

## CVE table

A **CVE** is the official ID for a known flaw. The score goes from 0 to 10. Read from the official CVE list on 2026-12-19.

| CVE | Product | Published | Score | Plain meaning |
|---|---|---|---|---|
| [2025-3248](https://www.cve.org/CVERecord?id=CVE-2025-3248) | Langflow before 1.3.0 | Apr 2025 | 9.8 | Anyone could run code, no login |
| [2025-6514](https://www.cve.org/CVERecord?id=CVE-2025-6514) | mcp-remote | Jul 2025 | 9.6 | Bad server runs commands on your computer |
| [2025-49596](https://www.cve.org/CVERecord?id=CVE-2025-49596) | MCP Inspector before 0.14.1 | Jun 2025 | 9.4 | Remote code execution |
| [2025-32711](https://www.cve.org/CVERecord?id=CVE-2025-32711) | Microsoft 365 Copilot | Jun 2025 | 9.3 | EchoLeak |
| [2025-32434](https://www.cve.org/CVERecord?id=CVE-2025-32434) | PyTorch 2.5.1 and earlier | Apr 2025 | 9.3 | "Safe" loading was not safe |
| [2025-68664](https://www.cve.org/CVERecord?id=CVE-2025-68664) | LangChain before 0.3.81 and 1.2.5 | Dec 2025 | 9.3 | Data treated as a trusted object |
| [2026-25253](https://www.cve.org/CVERecord?id=CVE-2026-25253) | OpenClaw before 2026.1.29 | Feb 2026 | 8.8 | One click leaks the token |
| [2025-59536](https://www.cve.org/CVERecord?id=CVE-2025-59536) | Claude Code before 1.0.111 | Oct 2025 | 8.7 | Project code ran before the trust question |
| [2025-54135](https://www.cve.org/CVERecord?id=CVE-2025-54135) | Cursor before 1.3.9 | Aug 2025 | 8.6 | Could create its own MCP settings |
| [2025-53773](https://www.cve.org/CVERecord?id=CVE-2025-53773) | GitHub Copilot and Visual Studio | Aug 2025 | 7.8 | Command injection |
| [2025-1550](https://www.cve.org/CVERecord?id=CVE-2025-1550) | Keras | Mar 2025 | 7.3 | Model file runs code |
| [2025-53109](https://www.cve.org/CVERecord?id=CVE-2025-53109) | MCP Filesystem server | Jul 2025 | 7.3 | Escapes its folder |
| [2025-54136](https://www.cve.org/CVERecord?id=CVE-2025-54136) | Cursor 1.2.4 and earlier | Aug 2025 | 7.2 | Changed settings stay trusted |
| [2024-37032](https://www.cve.org/CVERecord?id=CVE-2024-37032) | Ollama before 0.1.34 | May 2024 | none listed | Weak check on file paths |
| [2023-48022](https://www.cve.org/CVERecord?id=CVE-2023-48022) | Anyscale Ray | Nov 2023 | none listed | Open job API. **Disputed by the vendor** |
| [2023-29374](https://www.cve.org/CVERecord?id=CVE-2023-29374) | LangChain to 0.0.131 | Apr 2023 | none listed | Prompt injection ran Python |

## More cases from MITRE ATLAS 📘

| ID | Case | Date | Type |
|---|---|---|---|
| CS0009 | Tay chatbot poisoned by users | 2016 | Live learning |
| CS0015 | PyTorch dependency compromised | Dec 2022 | Supply chain |
| CS0024 | Morris II self-copying prompt | Mar 2024 | Research |
| CS0030 | LLM jacking | May 2024 | Stolen keys |
| CS0035 | Slack AI data exfiltration | Aug 2024 | Indirect injection |
| CS0040 | ChatGPT memory attack | 2024 | Memory |
| CS0041 | Rules File Backdoor | Mar 2025 | Supply chain |
| CS0042 | SesameOp backdoor used an AI API for control messages | Jul 2025 | Attacker uses AI |
| CS0045 | Data theft through an MCP server used by Cursor | Jun 2025 | MCP |
| CS0047 | Destructive prompt placed in the Amazon Q extension | Jul 2025 | Supply chain |
| CS0053 | Poisoned Postmark MCP server | Sep 2025 | Supply chain |
| CS0056 | Distillation campaigns against Claude | Feb 2026 | Model theft |

ATLAS lists 57 case studies in data version 5.6.0. [Browse them all](https://atlas.mitre.org/).

## Patterns across all of them

1. **Text became action** (EchoLeak, Cursor, Slack AI).
2. **Data became code** (Hugging Face, PyTorch, Keras).
3. **Trust did not expire** (Cursor, Postmark).
4. **A private tool was left public** (Ray, Langflow, OpenClaw).
5. **The agent could change its own rules** (Cursor, rule files).

If your design blocks these five, you have handled most of this page.

## Keep up to date

[AI Incident Database](https://incidentdatabase.ai/) · [AVID](https://avidml.org/) · [Embrace The Red](https://embracethered.com/blog/) · [Unit 42](https://unit42.paloaltonetworks.com/)

> Do not trust big incident numbers without a source. Researchers who [rebuilt 108 reported agent incidents](https://arxiv.org/abs/2611.26553) reproduced the harm in 89% of attempts. So about one in ten could not be confirmed.

---

<sub>⬅️ [Company Research](../17-company-research/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Career Roadmap](../19-career-roadmap/README.md) ➡️</sub>
