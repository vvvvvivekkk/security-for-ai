# Learning Curriculum

> **In one sentence:** eleven levels from zero to original research, each with free resources and a test you can pass or fail.

## How to use it

- Go in order, but **skip a level if you can already pass its test**.
- Spend about **30% reading and 70% doing**.
- Keep a learning log: one paragraph per day about what confused you.
- Times assume about 10 hours a week and are estimates.

```mermaid
flowchart TB
    L0[0 Computers] --> L1[1 Programming] --> L2[2 Security]
    L1 --> L3[3 Machine learning] --> L4[4 LLMs]
    L2 --> L5[5 LLM security]
    L4 --> L5
    L5 --> L6[6 Agents, RAG, MCP] --> L7[7 Red teaming]
    L6 --> L8[8 Secure architecture] --> L9[9 Operations]
    L7 --> L10[10 Research]
    L9 --> L10
```

---

## Level 0: How computers work · 2 weeks
**Needs:** nothing.  
**Learn:** files, programs, networks, web requests.  
**Use:** [CS50x](https://cs50.harvard.edu/x/) weeks 0 to 2 · [our page](../00-foundations/computer-science.md)  
**Do:** open your browser's developer tools and read one web request.  
**✅ Pass:** explain to a friend, in five minutes, what happens when you open a website.

## Level 1: Programming, Linux, Git · 8 weeks
**Needs:** level 0.  
**Learn:** Python, command line, Git, HTTP APIs, basic Docker.  
**Use:** [CS50x](https://cs50.harvard.edu/x/) · [Missing Semester](https://missing.csail.mit.edu/) · [Bandit](https://overthewire.org/wargames/bandit/)  
**Build:** a command line tool that calls a public API and saves the result.  
**✅ Pass:** Bandit level 15, and write a 100-line Python program **without AI help** and explain every line.

## Level 2: Security basics · 8 weeks
**Needs:** level 1.  
**Learn:** CIA triad, login versus permission, OWASP web risks, cryptography basics, cloud permissions.  
**Use:** [PortSwigger Academy](https://portswigger.net/web-security) · [CS 161 notes](https://cs161.org/) · [Cryptopals](https://cryptopals.com/) set 1  
**Build:** a small web app with three flaws, then fix them.  
**✅ Pass:** 30 PortSwigger labs, and a one-page threat model of your own app.

## Level 3: Machine learning · 8 weeks
**Needs:** level 1 and school maths.  
**Learn:** vectors, gradients, training, overfitting, PyTorch.  
**Use:** [Zero to Hero](https://karpathy.ai/zero-to-hero.html) · [fast.ai](https://course.fast.ai/) · [our page](../00-foundations/machine-learning.md)  
**Build:** a digit classifier, trained from scratch.  
**✅ Pass:** over 97% on MNIST, and explain the training loop on paper.

## Level 4: LLMs · 6 weeks
**Needs:** level 3.  
**Learn:** tokens, attention, fine-tuning, embeddings, RAG, tool calling.  
**Use:** [Hugging Face LLM course](https://huggingface.co/learn/llm-course/chapter1/1) · [CS224N](https://web.stanford.edu/class/cs224n/)  
**Build:** a question-answering app over ten of your own documents.  
**✅ Pass:** print the exact final prompt your app sends, and mark which parts are trusted.

## Level 5: LLM security and adversarial ML · 6 weeks
**Needs:** levels 2 and 4.  
**Learn:** injection, jailbreaks, adversarial examples, poisoning, privacy.  
**Use:** pages [02](../02-llm-security/README.md), [06](../06-adversarial-ml/README.md), [07](../07-model-security/README.md), [08](../08-ai-privacy/README.md) · [PortSwigger LLM labs](https://portswigger.net/web-security/llm-attacks) · [Adversarial tutorial](https://adversarial-ml-tutorial.org/)  
**Papers:** 1, 7 and 8 from the [starter list](../15-academic-papers/README.md)  
**Build:** attack your level 4 app and your level 3 classifier.  
**✅ Pass:** a table showing attack success **before and after** a fix, over at least 20 runs each.

## Level 6: Agents, RAG and MCP · 6 weeks
**Needs:** level 5.  
**Learn:** lethal trifecta, permission gates, tool poisoning, memory poisoning.  
**Use:** pages [03](../03-agent-security/README.md), [04](../04-mcp-security/README.md), [05](../05-rag-security/README.md) · [Agents course](https://huggingface.co/learn/agents-course/unit0/introduction) · [Agentic AI MOOC](https://llmagents-learning.org/)  
**Papers:** 3, 4 and 5.  
**Build:** an agent with three tools, and a permission gate outside the model.  
**✅ Pass:** your gate blocks "read private data, then send it outside" **even when the model is fooled on purpose**.

## Level 7: Red teaming · 6 weeks
**Needs:** level 6.  
**Learn:** scope, hypotheses, evidence, severity, reports.  
**Use:** [page 11](../11-ai-red-teaming/README.md) · garak, PyRIT, promptfoo, AgentDojo  
**Papers:** 2 and 6.  
**Build:** a full test of your own agent, with a report.  
**✅ Pass:** a stranger can repeat your main finding using only the report.

## Level 8: Secure architecture · 8 weeks
**Needs:** level 6 and basic cloud.  
**Learn:** identity, sandboxing, secrets, Kubernetes, supply chain.  
**Use:** pages [09](../09-ai-supply-chain/README.md), [10](../10-cloud-infrastructure/README.md), [23](../23-reference-architectures/README.md)  
**Build:** deploy your agent with a sandbox, an outbound allowlist and signed images.  
**✅ Pass:** code inside the sandbox cannot reach the internet or read a secret, shown by a test.

## Level 9: Operations · 6 weeks
**Needs:** level 8.  
**Learn:** tracing, detection rules, incident response.  
**Use:** [page 12](../12-blue-team-detection/README.md) · [GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai)  
**Build:** five detection rules on your own agent's logs.  
**✅ Pass:** a friend attacks at a time you do not know; you find it and rebuild the story from logs alone.

## Level 10: Research · ongoing
**Needs:** level 7, and 8 or 9.  
**Learn:** reading critically, experiment design, writing.  
**Use:** [research gaps](../22-research-gaps/README.md) · [On Evaluating Adversarial Robustness](https://arxiv.org/abs/1902.06705)  
**Build:** repeat one published result, then change one thing.  
**✅ Pass:** a public write-up with code, limits and a result that could have gone the other way.

---

## Self-scoring

| Score | Meaning |
|---|---|
| 0 | Never heard of it |
| 1 | I have read about it |
| 2 | I did it by following a guide |
| 3 | I did it without a guide |
| 4 | I can teach it and answer questions |

Move on at **3**.

## Warning about learning with AI

AI assistants make it easy to finish projects you do not understand. For each project, close the assistant and rebuild one part from memory. If you cannot, you have found your next lesson.

Next: [hands-on projects](../21-hands-on-projects/README.md) · [90-day and 12-month plans](../26-progress-and-next-steps/README.md)

---

<sub>⬅️ [Career Roadmap](../19-career-roadmap/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Hands-on Projects](../21-hands-on-projects/README.md) ➡️</sub>
