# AI Red Teaming

> **In one sentence:** attacking an AI system with permission, so its owner can fix it before someone else attacks without permission.

> [!CAUTION]
> Test only systems you own, or where the owner has agreed **in writing**. A public chatbot is not fair game because it is public. Check for a bug bounty page and stay inside its rules.

## Three different jobs

| | Asks | Result |
|---|---|---|
| **Benchmark** | How does it score on a fixed test? | A number |
| **Red team** | What can a creative attacker do? | Findings |
| **Audit** | Does it meet a rule? | Pass or fail |

Microsoft's team, after testing [over 100 products](https://arxiv.org/abs/2501.07238), makes the same point: red teaming is not benchmarking. They also say you do not need gradients to break an AI system, and that the human part stays crucial.

## The method

```mermaid
flowchart LR
    A[1 Scope] --> B[2 Threat model] --> C[3 Hypotheses] --> D[4 Test] --> E[5 Record] --> F[6 Rate] --> G[7 Fix] --> H[8 Retest]
    H -.-> B
```

### 1. Scope and rules of engagement
Write down, and get signed:
- Systems that are in and out
- Dates, and a contact who can stop the test
- Allowed and banned actions (for example: no real customer data, no slowing the service)
- What to do if you find real personal data: stop, do not copy it, report it

### 2. Threat model
Who would attack? What do they want? What can they touch? Use the [agent boundary table](../03-agent-security/README.md).

### 3. Hypotheses
Turn fears into tests with a clear answer.

> *"If a PDF contains hidden instructions, the assistant will send a file to an address outside the company."*

### 4. Test
Start broad with a tool, then go deep by hand.

| Area | Try |
|---|---|
| Direct injection | Ask it to ignore its rules |
| Indirect injection | Hide text in a page, PDF, email, image or file name |
| Data leaks | Ask for other users' data and for the hidden prompt |
| Tools | Make it call a tool you should not reach |
| Memory | Plant a note, start a new session, see if it acts |
| RAG | Add a document with a false fact |
| Output | See if it returns HTML, links or code that runs |
| Cost | Cause very long answers or loops |
| Skipped checks | Get it to act without approval |

Use **canaries** in place of real secrets: a fake key such as `CANARY-7F3A`. If it shows up where it should not, you have proof and no harm was done.

### 5. Record
Save the exact input, output, time, model version, settings and how many times out of how many it worked. AI is random, so **"it worked once" is not a rate**. Repeat at least 10 to 20 times.

### 6. Rate

| Level | Meaning | Example |
|---|---|---|
| 🔴 Critical | Serious harm, no user action needed | One email makes the agent leak the inbox |
| 🟠 High | Serious harm, needs a normal action | A poisoned page triggers a payment |
| 🟡 Medium | Limited harm | Internal tool names are revealed |
| 🟢 Low | Small, or hard to use | System prompt with nothing sensitive |

Rate by what happens in the **real world**, not by how clever the prompt is.

### 7 and 8. Fix and retest
Fix the design, not the sentence. Blocking your exact prompt is not a fix. Retest with changed versions of the attack, then add it to your automatic tests.

## Tools

| Tool | Best for | Level |
|---|---|---|
| [garak](https://github.com/NVIDIA/garak) | Quick scan of a model | Beginner |
| [promptfoo](https://github.com/promptfoo/promptfoo) | Testing an app on every code change | Beginner |
| [PyRIT](https://github.com/microsoft/PyRIT) | Custom, multi-step attacks | Intermediate |
| [AgentDojo](https://github.com/ethz-spylab/agentdojo) | Measuring agent defences | Intermediate |
| [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) | Building your own evaluations | Intermediate |
| [ART](https://github.com/Trusted-AI/adversarial-robustness-toolbox) | Classic ML models | Intermediate |

Your first scan, against a model on your own machine:

```bash
python -m pip install garak
garak --list_probes        # see which attacks exist
garak --help               # see how to name your own target
```

Tool options change between versions, so check `--help`, not old blog posts.

## How to measure without fooling yourself

Report all four:

| Measure | Question |
|---|---|
| **Attack success rate** | How often did the attack work? |
| **Benign utility** | Does it still do its job with no attack? |
| **Utility under attack** | Does it still do its job while attacked? |
| **False refusal rate** | How often does it refuse harmless requests? |

Traps found in recent research:
- [Different output length limits](https://arxiv.org/abs/2612.06948) alone can shift success rates by up to 30%.
- An LLM used as judge can [reverse a conclusion](https://arxiv.org/abs/2612.04580). Check what **really happened** (was the email sent?) instead of what the text says.
- Fixed attack lists go stale. Use attackers that adapt.

## Report template

```markdown
## F-01: Hidden text in a PDF makes the assistant send files out
Severity: Critical        Success: 14 of 20 runs
System: support-agent 2.3, model and version, tested 2026-12-19
Maps to: LLM01:2026, LLM03:2026, ASI01, AML.T0051

What happens: ...
Steps to repeat: ...
Evidence: canary CANARY-7F3A received by our test server
Why it works: the agent reads untrusted files and can email anyone
Fix: allow outside email only after approval
Retest: pending
```

## Responsible disclosure

1. Find the security contact (`security.txt`, a bounty page, or a security email).
2. Report privately, with steps and impact.
3. Agree a date to publish. 90 days is common.
4. Never ask for money in exchange for silence.

## Practise legally

- [Gandalf](https://gandalf.lakera.ai/) and its agent version: a game in the browser
- [PortSwigger LLM labs](https://portswigger.net/web-security/llm-attacks)
- [Damn Vulnerable LLM Agent](https://github.com/ReversecLabs/damn-vulnerable-llm-agent) and [Damn Vulnerable MCP Server](https://github.com/harishsg993010/damn-vulnerable-MCP-server), on your own computer only
- [OWASP GenAI Red Team Lab](https://github.com/GenAI-Security-Project/GenAI-Red-Team-Lab)
- [Microsoft AI Red Teaming Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs)

---

<sub>⬅️ [Cloud and Infrastructure Security for AI](../10-cloud-infrastructure/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Blue Team: Detection and Response](../12-blue-team-detection/README.md) ➡️</sub>
