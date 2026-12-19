# Reference Architectures

> **In one sentence:** five drawings you can copy when building an AI system, from a simple chatbot to many agents.

**How to use this page:** find the smallest design that fits. Every extra box is something else to protect.

| You are building | Use | Risk |
|---|---|---|
| A chatbot with no private data | [1](#1-simple-chatbot) | 🟢 |
| Questions over company documents | [2](#2-secure-rag) | 🟡 |
| An assistant that acts | [3](#3-secure-agent) | 🟠 |
| An app with many tools | [4](#4-mcp-gateway) | 🟠 |
| Several agents together | [5](#5-multi-agent-system) | 🔴 |

**Colours:** 🟥 untrusted · 🟦 your control · 🟩 protected

---

## 1. Simple chatbot

```mermaid
flowchart LR
    U[User]:::bad --> G[Gateway<br/>login, limits]:::ctl --> A[App]:::ctl --> M[LLM]:::bad
    M --> O[Output check<br/>escape, remove links]:::ctl --> U
    A --> L[(Logs, masked)]:::good
    classDef bad fill:#ffe0e0,stroke:#c0392b,color:#222
    classDef ctl fill:#e0ecff,stroke:#2c5fb3,color:#222
    classDef good fill:#e0f5e6,stroke:#2e8b57,color:#222
```

**Must have:** token and spending limits, escaped output, no secrets in the prompt.  
**Assume:** the system prompt will be read by someone.  
**Left over:** wrong or rude answers.

## 2. Secure RAG

```mermaid
flowchart LR
    U[User]:::bad --> A[App]:::ctl
    A --> I[Identity<br/>which groups?]:::ctl
    I --> Q[Search WITH<br/>permission filter]:::ctl
    Q --> V[(Vectors<br/>+ owner labels)]:::good
    Q --> P[Prompt builder<br/>marks text as reference]:::ctl
    P --> M[LLM, no tools]:::bad --> O[Output check<br/>+ sources]:::ctl --> U
    D[New document]:::bad --> S[Review, source label,<br/>hidden text scan]:::ctl --> V
    classDef bad fill:#ffe0e0,stroke:#c0392b,color:#222
    classDef ctl fill:#e0ecff,stroke:#2c5fb3,color:#222
    classDef good fill:#e0f5e6,stroke:#2e8b57,color:#222
```

**Must have:** the filter is inside the query; groups come from login; delete also removes vectors.  
**Why "no tools":** injected text can then spoil an answer, but cannot act.  
**Left over:** a trusted author can still write something false.

## 3. Secure agent

```mermaid
flowchart TB
    U[User]:::ctl --> PL[Planner LLM<br/>sees the request only]:::bad
    PL --> GA{Permission gate<br/>in your code}:::ctl
    GA -->|low risk| T[Tools<br/>with the user's rights]:::good
    GA -->|high risk| H[Ask the user<br/>exact details]:::ctl
    H -->|yes| T
    GA -->|not allowed| X[Deny and log]:::ctl
    T --> W[Outside content]:::bad
    W --> R[Reader LLM<br/>NO tools]:::bad
    R -->|checked fields only| GA
    T --> SB[Sandbox<br/>no secrets, outbound allowlist]:::good
    GA --> L[(Audit log)]:::good
    classDef bad fill:#ffe0e0,stroke:#c0392b,color:#222
    classDef ctl fill:#e0ecff,stroke:#2c5fb3,color:#222
    classDef good fill:#e0f5e6,stroke:#2e8b57,color:#222
```

**The key idea:** the model that *reads* strangers' text has no tools, and the model that *has* tools never reads that text directly. This is the [dual LLM pattern](../03-agent-security/README.md#six-safer-designs).

**"Checked fields only" means** the reader returns, for example, a date and an amount in a fixed format, not free text.

**Must have:** the gate is ordinary code, approvals show real details, and there is a tested stop button.  
**Cost:** less flexible. CaMeL, a stricter version, solved 77% of tasks against 84% with no defence.  
**Left over:** a false value in a correct format; a person approving by mistake.

## 4. MCP gateway

```mermaid
flowchart LR
    H[AI apps]:::ctl --> GW[MCP gateway]:::ctl
    GW --> R[(Approved list<br/>+ fingerprints)]:::good
    GW --> PO[Policy<br/>who, what, how much]:::ctl
    GW --> TB[Token broker<br/>separate token per server]:::ctl
    TB --> S1[Internal server]:::good
    TB --> S2[Vendor server]:::bad
    TB --> S3[Local server<br/>in a container]:::bad
    GW --> L[(Logs)]:::good
    classDef bad fill:#ffe0e0,stroke:#c0392b,color:#222
    classDef ctl fill:#e0ecff,stroke:#2c5fb3,color:#222
    classDef good fill:#e0f5e6,stroke:#2e8b57,color:#222
```

**Must have:** only listed servers; a changed tool is held for review; no token is passed through; returned data is filtered too.  
**Left over:** [allowed calls can reach linked data](../22-research-gaps/README.md#3-allowed-calls-reach-too-far), and gateways see everything, so protect them very well.

## 5. Multi-agent system

```mermaid
flowchart TB
    U[User]:::ctl --> C[Coordinator]:::ctl
    C -->|"token: read only, 10 min"| A1[Research agent]:::bad
    C -->|"token: write drafts, 10 min"| A2[Writing agent]:::bad
    A1 -->|signed, fixed format| B{{Message bus<br/>checks every message}}:::ctl
    A2 --> B
    B --> C
    C --> K[Limits: steps, depth, cost]:::ctl
    C --> H[Person approves<br/>final action]:::ctl
    classDef bad fill:#ffe0e0,stroke:#c0392b,color:#222
    classDef ctl fill:#e0ecff,stroke:#2c5fb3,color:#222
```

**Must have:** each agent has its own identity; rights shrink at every step; messages are treated as data; hard limits stop loops.  
**Left over:** agents agreeing on the same mistake. **First ask whether one agent would do.**

---

## Controls by design

| Control | 1 | 2 | 3 | 4 | 5 |
|---|:-:|:-:|:-:|:-:|:-:|
| Login and limits | ✅ | ✅ | ✅ | ✅ | ✅ |
| Output check | ✅ | ✅ | ✅ | ✅ | ✅ |
| Permission filter on data | | ✅ | ✅ | ✅ | ✅ |
| Permission gate | | | ✅ | ✅ | ✅ |
| Sandbox | | | ✅ | ✅ | ✅ |
| Human approval | | | ✅ | 🟡 | ✅ |
| Tool fingerprints | | | 🟡 | ✅ | ✅ |
| Agent identity | | | 🟡 | ✅ | ✅ |
| Stop button | | | ✅ | ✅ | ✅ |

✅ needed · 🟡 recommended

## Policy example

In [Rego](https://github.com/open-policy-agent/opa), the language of OPA:

```rego
package agent

default allow := false

# Reading is fine for documents the user can see
allow if {
    input.tool == "read_document"
    some group in input.user.groups
    group in input.document.allowed_groups
}

# Email needs approval for this exact address
allow if {
    input.tool == "send_email"
    input.approval.to == input.args.to
    input.approval.user == input.user.id
}
```

`default allow := false` is the most important line. Anything you forgot is refused.

## Before going live

- [ ] Draw your own version and mark every 🟥
- [ ] For each 🟥, write what happens if it is fully hostile
- [ ] Test the stop button
- [ ] Test the sandbox from the inside
- [ ] Run the [red team steps](../11-ai-red-teaming/README.md)
- [ ] Name the person who owns the remaining risk

These designs combine published guidance. They were not deployed and tested as complete systems for this repo.

## Sources

[Design patterns paper](https://arxiv.org/abs/2506.08837) · [CaMeL](https://arxiv.org/abs/2503.18813) · [MCP security guidance](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) · [OWASP architecture appendix](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/Appendix_B_LLM_Application_Architecture_and_Threat_Modeling.md)

---

<sub>⬅️ [Research Gaps](../22-research-gaps/README.md) · 🏠 [Home](../README.md) · [Glossary](../24-glossary/README.md) ➡️</sub>
