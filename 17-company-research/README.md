# Company Research

> **In one sentence:** what big companies publish about securing AI, with facts kept apart from marketing.

## How to read a company page

| Kind of statement | Example | Trust |
|---|---|---|
| **Admission** | "Prompt injection is not solved" | ✅ High. It goes against their own interest |
| **Method you can repeat** | Open code, a paper | ✅ High |
| **Official flaw record** | A CVE | ✅ High |
| **Own measurement** | "84% fewer prompts" | 🟡 Useful, not independent |
| **Product promise** | "Complete AI protection" | ❌ Marketing |

## At a glance

| Company | Main public contribution | Can you use it? |
|---|---|---|
| Microsoft | PyRIT, red team lessons | ✅ Open source |
| Google | SAIF, layered defence, Model Armor | 🟡 Framework free, product paid |
| Google DeepMind | CaMeL, Gemini lessons | ✅ Papers and code |
| Anthropic | Sandboxing, poisoning research, honest limits | 🟡 Papers; some tools |
| OpenAI | Instruction hierarchy, Guardrails | 🟡 Paper; guardrails open in Preview |
| Meta | Rule of Two, Purple Llama | ✅ Mostly open, read each license |
| NVIDIA | garak, NeMo Guardrails, sandbox guide | ✅ Open source |
| AWS | Scoping Matrix, Cedar, Firecracker | ✅ Several open |
| Cisco | MCP, skill and A2A scanners | ✅ Open source |
| Hugging Face | Safetensors, incident report | ✅ Open source |
| Databricks | AI Security Framework | 🟡 Free document |
| IBM | Started ART; yearly breach report | ✅ / 🟡 |
| Palo Alto Networks | Prisma AIRS, Unit 42 research | 🟡 Research free, product paid |
| CrowdStrike | Falcon Guardian | ❌ Product |

## Details

### Microsoft
- **Problem:** testing many AI products quickly.
- **Published:** [PyRIT](https://github.com/microsoft/PyRIT), [lessons from over 100 products](https://arxiv.org/abs/2501.07238), [red team documentation](https://learn.microsoft.com/en-us/security/ai-red-team/).
- **Controls described:** Prompt Shields, which look for attacks in user text and documents.
- **Check for yourself:** run PyRIT. Their product was also hit by [EchoLeak](../18-security-incidents/README.md).
- **Lesson:** know what the system can do before you attack it.

### Google and Google DeepMind
- **Problem:** Gemini reads your email and documents, which strangers can write to.
- **Published:** [SAIF](https://saif.google/), a [layered defence](https://blog.google/security/mitigating-prompt-injection-attacks/), [lessons from defending Gemini](https://arxiv.org/abs/2505.14534), [CaMeL](https://arxiv.org/abs/2503.18813).
- **Controls described:** hardened model, injection classifiers, cleaning of links and images, and more.
- **Check for yourself:** CaMeL code is open. Google says it is not a Google product.
- **Lesson:** test with attackers that adapt, continuously.

### Anthropic
- **Problem:** agents that use browsers and write code.
- **Published:** [browser agent defences](https://www.anthropic.com/research/prompt-injection-defenses), [sandboxing](https://www.anthropic.com/research/claude-code-sandboxing), [poisoning study](https://arxiv.org/abs/2510.07192).
- **Their number:** sandboxing cut permission prompts by 84% *in their own use*.
- **Balance:** Claude Code has had [its own CVE](https://www.cve.org/CVERecord?id=CVE-2025-59536).
- **Lesson:** a good sandbox also improves the user experience, because there are fewer questions.

### OpenAI
- **Published:** [instruction hierarchy](https://arxiv.org/abs/2404.13208), [prompt injection explainer](https://openai.com/index/prompt-injections/), [Guardrails](https://github.com/openai/openai-guardrails-python).
- **Also:** promptfoo's README says it is now part of OpenAI and remains MIT.
- **Lesson:** ranking who may give orders helps, but it is training, not a wall.

### Meta
- **Published:** [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/), [Purple Llama](https://github.com/meta-llama/PurpleLlama).
- **Lesson:** the simplest useful rule for agent design today.

### NVIDIA
- **Published:** [garak](https://github.com/NVIDIA/garak), [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails), [sandbox guide](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/).
- **Lesson:** stop agents from editing their own settings.

### Amazon Web Services
- **Published:** [AI Security Scoping Matrix](https://aws.amazon.com/ai/security/generative-ai-scoping-matrix/), [Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html), [Cedar](https://github.com/cedar-policy/cedar).
- **Lesson:** your duties depend on how much of the AI you own, from a public chatbot (scope 1) to your own trained model (scope 5).

### Hugging Face
- **Published:** [safetensors](https://github.com/huggingface/safetensors), [pickle scanning](https://huggingface.co/docs/hub/security-pickle), a frank [incident report](https://huggingface.co/blog/security-incident-july-2026).
- **Lesson:** an honest incident report teaches more than any whitepaper.

### Cisco
- **Published:** [MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner), [Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner), [A2A Scanner](https://github.com/cisco-ai-defense/a2a-scanner).
- **Independent check:** one mode of the MCP scanner caught every bad package but [also flagged every good one](https://arxiv.org/abs/2612.16868).

### Databricks, IBM, Palo Alto Networks, CrowdStrike
- [Databricks AI Security Framework](https://www.databricks.com/resources/whitepaper/databricks-ai-security-framework-dasf): risks and controls across a data platform.
- [IBM Cost of a Data Breach 2026](https://www.ibm.com/reports/data-breach): reports an average of USD 4.99 million, up 12%. IBM sells security, so treat it as survey data.
- [Palo Alto Unit 42](https://unit42.paloaltonetworks.com/): free threat research.
- [CrowdStrike Falcon Guardian](https://www.crowdstrike.com/en-us/platform/falcon-guardian-aidr/): a product page. Nothing here was independently checked.

## What nobody publishes

- How often their guardrails **miss** real attacks
- How many incidents they had and did not disclose
- Full test sets and prompts
- What their safety layers cost in speed and refusals

Ask vendors for the first one. The answer tells you a lot.

## Where they agree

1. Prompt injection will sometimes succeed.
2. Use several layers.
3. Give agents fewer rights.
4. Isolate code that an AI writes.
5. Keep a person in charge of serious actions.

Competitors agreeing on this is the strongest evidence on the page.

---

<sub>⬅️ [Universities and Labs](../16-universities-and-labs/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Security Incidents](../18-security-incidents/README.md) ➡️</sub>
