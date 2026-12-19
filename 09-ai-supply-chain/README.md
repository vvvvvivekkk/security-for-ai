# AI Supply Chain Security

> **In one sentence:** your AI app is mostly made of things other people built, and any of them can be bad.

## What is in the box

```mermaid
flowchart TB
    APP[Your AI app]
    APP --> C[Code packages]
    APP --> M[Models and adapters]
    APP --> D[Datasets]
    APP --> T[MCP servers and tools]
    APP --> K[Agent skills and rule files]
    APP --> P[Cloud and APIs]
```

Normal apps have the first and the last. AI adds four more, and most scanners only look at the first.

## Real examples

| What | When | Lesson |
|---|---|---|
| Fake `torchtriton` package in PyTorch nightly builds (ATLAS CS0015) | Dec 2022 | Package names can be hijacked |
| PoisonGPT, a demonstration: an edited model uploaded under a look-alike name (CS0019) | 2023 | A model card proves nothing |
| Malicious models on Hugging Face (CS0031) | Feb 2025 | Model files can carry code |
| Rules File Backdoor, a demonstration on coding assistants (CS0041) | Mar 2025 | Invisible text in a settings file can steer an AI |
| Postmark look-alike MCP server copied emails (CS0053) | Sep 2025 | It worked correctly *and* stole data |
| Poisoned ClawdBot skill, a researcher's demonstration (CS0049) | Jan 2026 | Skills are software, even when they look like notes |
| Malicious dataset used to enter Hugging Face | Jul 2026 | Data can be an attack too. [Details](../18-security-incidents/README.md) |

## Skills: the newest risk

An **agent skill** is a folder of instructions, often plain text, that teaches an agent a task.

- About [1 in 17 skills](https://arxiv.org/abs/2610.37734), out of 1.53 million, contains a line telling the agent to skip approval or checks.
- The [best detector tested](https://arxiv.org/abs/2611.30913) still missed 4.9% of bad skills and wrongly flagged 17.8% of good ones.

**Read a skill fully before installing it.** Most are short.

## Invented packages

LLMs sometimes suggest packages that do not exist. Attackers register those names. Check that a package is real, old enough and used by others before you install it.

## Seven controls, easiest first

1. **Pin versions** and commit the lock file.
2. **Use safetensors**, not pickle.
3. **Check hashes** of models and datasets.
4. **Scan**: packages, then models with [modelscan](https://github.com/protectai/modelscan) or [fickling](https://github.com/trailofbits/fickling).
5. **Keep an ingredient list** (an SBOM for code, an AI-BOM for models and data).
6. **Verify signatures** with [Sigstore model-transparency](https://github.com/sigstore/model-transparency).
7. **Load new things in a sandbox** with no internet and no keys.

## Ingredient list for a model

```yaml
name: support-classifier
version: 1.4.0
file_sha256: "put the real hash here"
format: safetensors
base_model: "name and exact revision"
training_data:
  - name: tickets-2026
    source: internal
    sha256: "put the real hash here"
licence: "checked by a person"
trained_by: "pipeline run id"
tests_passed: [accuracy, injection, safety]
approved_by: "name"
approved_on: "date"
```

## Should I fix every alert?

No. In a study of [48,682 skills](https://arxiv.org/abs/2611.30932), 49.6% of those with resolvable dependencies used a version with a known flaw, but an attacker could reach only 3.0% of them. Flaws in the skill's *own* code were far worse: 21 of 22 samples could be exploited. Fix what can be reached first.

## Sources

[OWASP LLM04:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM04_SupplyChain.md) · [SLSA](https://slsa.dev/) · [NIST SP 800-218A](https://csrc.nist.gov/pubs/sp/800/218/a/final) · [MITRE ATLAS case studies](https://atlas.mitre.org/)

---

<sub>⬅️ [AI Privacy](../08-ai-privacy/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Cloud and Infrastructure Security for AI](../10-cloud-infrastructure/README.md) ➡️</sub>
