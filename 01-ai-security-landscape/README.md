# The AI Security Landscape

> **In one sentence:** what AI security is, how it got here, and what matters most at the end of 2026.

## Three things people call "AI security"

| Phrase | Meaning | This repo covers it? |
|---|---|---|
| **Security of AI** | Protecting AI systems from attack | ✅ Main topic |
| **AI for security** | Using AI to defend ordinary systems | Only in [blue team](../12-blue-team-detection/README.md) |
| **Security from AI** | Defending against attackers who use AI | Only in [incidents](../18-security-incidents/README.md) |

**AI safety** is a neighbour. Safety asks "could the AI cause harm by itself?" Security asks "could an *attacker* make it cause harm?" With agents, the two overlap more every year.

## The map

```mermaid
mindmap
  root((Security of AI))
    The model
      Adversarial examples
      Poisoning and backdoors
      Theft and extraction
      Privacy leaks
    The app
      Prompt injection
      Jailbreaks
      Unsafe output handling
      RAG poisoning
    The agent
      Too much permission
      Memory poisoning
      MCP and tool poisoning
      Agent to agent trust
    The platform
      Supply chain
      Cloud and GPUs
      Monitoring
      Governance
```

## How we got here

| Year | What happened | Why it mattered |
|---|---|---|
| 2013 to 2014 | [Szegedy et al.](https://arxiv.org/abs/1312.6199) show tiny changes fool image models | The field begins |
| 2016 | [Model theft](https://arxiv.org/abs/1609.02943) and [membership inference](https://arxiv.org/abs/1610.05820) papers; Microsoft's Tay chatbot is manipulated by users | Models leak, and live learning is risky |
| 2017 | [BadNets](https://arxiv.org/abs/1708.06733) | A model can be a Trojan horse |
| 2018 | [Obfuscated gradients](https://arxiv.org/abs/1802.00420) breaks many defences | Teaches the field to test honestly |
| 2020 | [Training data pulled from GPT-2](https://arxiv.org/abs/2012.07805) | LLMs memorise |
| 2022 | [Prompt injection](https://arxiv.org/abs/2211.09527) studied | The LLM era begins |
| 2023 | [Indirect prompt injection](https://arxiv.org/abs/2302.12173); first OWASP LLM Top 10 | Attackers no longer need to talk to the AI |
| 2024 | [AgentDojo](https://arxiv.org/abs/2406.13352); MCP released in November | Focus moves from chat to action |
| 2025 | EchoLeak (CVE-2025-32711), MCP flaws, [twelve defences broken](https://arxiv.org/abs/2510.09023); OWASP agentic list in December | Attacks reach real products |
| 2026 | OpenClaw flaws, Hugging Face breached by an autonomous AI attacker, OWASP LLM Top 10 2026, NIST framework 2.0 draft | Agents are both target and attacker |

## Five things that are true right now

**1. Prompt injection is not solved.** [Meta](https://ai.meta.com/blog/practical-ai-agent-security/) calls it a fundamental, unsolved weakness in all LLMs. [OpenAI](https://openai.com/index/prompt-injections/) calls it a frontier security challenge and [Anthropic](https://www.anthropic.com/research/prompt-injection-defenses) says it is far from solved. Plan for it to succeed sometimes.

**2. The best advice has moved outside the model.** OWASP's 2026 list opens by telling builders to stop trying to make a model that cannot be fooled and to design the system so nothing important breaks when it is.

**3. Expert worry and real incidents do not match.** OWASP compared votes with 6,639 sortable incidents. Prompt injection was first by vote but fell out of the top ten by incident count. **Misinformation** was low by vote and high by incidents. OWASP's reading is that mature teams already spend heavily on blocking injection, so fewer clean cases are reported.

**4. Agent supply chains are the new soft spot.** One study of 48,682 skills found that about half of those with resolvable dependencies used a version with a known flaw. The same study found only 3% of those flaws were reachable, so raw counts exaggerate the danger.

**5. Scanners are not proof.** In one 2026 test of MCP scanners, one caught everything but also flagged every safe package. Another caught 3%. Use them as a hint.

## Who buys and sells

| Group | Examples |
|---|---|
| Model labs | OpenAI, Anthropic, Google DeepMind, Meta |
| Cloud guardrails | AWS Bedrock Guardrails, Google Model Armor, Microsoft Prompt Shields |
| Security vendors | Palo Alto Prisma AIRS, CrowdStrike Falcon Guardian, Cisco AI Defense |
| Specialists | HiddenLayer, Lakera, Snyk |
| Open source | garak, PyRIT, promptfoo, NeMo Guardrails |

No market-size numbers are given here. The published ones come from sellers and were not checked.

## Frameworks in one table

| Framework | Use it to |
|---|---|
| [OWASP LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | Check an LLM app for common risks |
| [OWASP Agentic Top 10](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | Check an agent |
| [MITRE ATLAS](https://atlas.mitre.org/) | Describe how attackers behave |
| [NIST AI 100-2](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | Use correct words for ML attacks |
| [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | Run a risk programme |
| [Google SAIF](https://saif.google/) | Find which controls belong where |

No single one is enough. See [governance](../13-ai-governance/README.md).

---

<sub>⬅️ [LLM Fundamentals](../00-foundations/llm-fundamentals.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [LLM Security](../02-llm-security/README.md) ➡️</sub>
