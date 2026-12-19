# AI Governance

> **In one sentence:** the rules, roles and records that make sure someone is responsible for an AI system.

## Why engineers should care

Governance answers four questions that code cannot:

1. **Who** decided this AI may do this?
2. **What** could go wrong, and who accepted that risk?
3. **How** do we know the controls work?
4. **What** happens when it fails?

## Which framework for what?

| Framework | Type | Cost | Best for |
|---|---|---|---|
| [OWASP LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | Risk list | Free | Builders |
| [OWASP Agentic Top 10](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | Risk list | Free | Agent builders |
| [OWASP AISVS](https://github.com/OWASP/AISVS) | Testable requirements | Free | Checking that controls exist |
| [MITRE ATLAS](https://atlas.mitre.org/) | Attacker behaviour | Free | Red and blue teams |
| [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | Risk process | Free | Organisations |
| [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) | GenAI profile | Free | Organisations using GenAI |
| [NIST AI 100-2](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | Vocabulary | Free | Everyone |
| [Google SAIF](https://saif.google/) | Control map | Free | Architects |
| [CSA AI Controls Matrix](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix) | Control list | Free | Cloud and audit teams |
| [ISO/IEC 42001](https://www.iso.org/standard/42001) | Management system you can be certified in | Paid | Companies that need a certificate |

> **No framework makes you secure.** They help you not to forget things. A team can pass every checklist and still give its agent an admin key.

## News to know: NIST is changing its framework

On **9 December 2026**, NIST released a draft of version 2.0, the first update since 2023. NIST's page now names it the *Super Intelligence Risk Management Framework (SI RMF)*. Public comments are open until **8 February 2027**.

It is a **draft**. Version 1.0 is still the published final version, so keep using it and watch this one.

## Threats mapped to everything

| Threat | Asset | Who attacks | Boundary | Main control | Detect with | What risk is left |
|---|---|---|---|---|---|---|
| Indirect injection<br/>LLM01, ASI01, AML.T0051 | User data, accounts | Any outsider | Content → model | Least privilege, separated design | Read-then-send pattern | Some attacks will get through |
| Excessive agency<br/>LLM03, ASI02, ASI03 | Connected systems | Outsider or accident | Agent → tool | Permission gate, approval | Denied calls, new tools | Approved mistakes |
| Data leak<br/>LLM02, AML.T0086 | Private data | Outsider, other user | Output | Per-user filters | Canaries, output scan | Guessing from allowed data |
| Poisoning<br/>LLM05, AML.T0020 | Model quality | Data supplier | Data → training | Provenance, review | Behaviour tests | Hidden triggers |
| RAG attacks<br/>LLM09, AML.T0070 | Answers | Document author | Library → prompt | Control who can write | Source tracking | Trusted authors can be wrong |
| Supply chain<br/>LLM04, ASI04, AML.T0010 | Everything | Package author | Download → run | Pin, scan, sign, sandbox | Change alerts | Brand-new attacks |
| Memory poisoning<br/>ASI06, AML.T0080 | Future sessions | Outsider | Content → memory | Check writes | Write-after-read pattern | Slow, subtle changes |
| Model theft<br/>AML.T0024 | Model | Competitor | API | Rate limits, less detail | Linked accounts | Slow theft |
| Cost attack<br/>LLM06, AML.T0034 | Money, uptime | Anyone | API | Caps | Cost alerts | Damage up to the cap |

## Laws

**European Union:** the AI Act entered into force on 1 August 2024 and applies in stages. Rules on banned uses began on 2 February 2025, and rules for general-purpose models on 2 August 2025. Later dates have been changed since, so use the [current timeline](https://artificialintelligenceact.eu/implementation-timeline/) and check the official text.

**Elsewhere:** rules differ and change often. This page is not legal advice.

## A starter kit for a small team

You can do all of this in a week with a shared document.

1. **Inventory**: list every AI tool in use, who owns it and what data it sees.
2. **Sort by risk**: low (public data, no actions), medium (private data), high (acts by itself, or affects people).
3. **Simple rules**: what staff may and may not paste into AI tools.
4. **Review gate**: high-risk uses need a named approver and a red team test.
5. **Incident contact**: one name, one phone number.
6. **Review every three months.**

### One-page risk record

```markdown
System:            Support agent
Owner:             (a person, not a team)
Data it sees:      Customer emails, order history
What it can do:    Draft replies. Refund up to a set limit
Worst case:        Attacker triggers refunds through an email
Controls:          Refund needs approval; daily cap; full logging
Last tested:       (date, by whom)
Risk left over:    Accepted by (name) until (date)
```

---

<sub>⬅️ [Blue Team: Detection and Response](../12-blue-team-detection/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [GitHub Repositories](../14-github-repositories/README.md) ➡️</sub>
