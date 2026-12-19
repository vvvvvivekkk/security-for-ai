# Blue Team: Detection and Response

> **In one sentence:** how to notice an attack on an AI system, and what to do in the first hour.

**Red team** attacks. **Blue team** defends. This page is for the defenders.

## Why AI is hard to monitor

A normal attack looks strange: odd files, odd ports. An attack on an agent can look **normal**: the right agent used the right tool with a valid login. Only the *reason* is wrong. So you must log enough to rebuild the story.

## What to log

| Event | Record |
|---|---|
| Every model call | Time, user, agent identity, model and version, token counts |
| Every input source | Where the text came from and whether it was trusted |
| Every tool call | Tool, arguments, result size, allowed or denied, why |
| Every approval | What was shown, who answered, when |
| Every memory write | Content hash, source, session |
| Every retrieval | Document IDs, user's permissions |
| Every configuration change | Prompt version, tool list hash |

Use one **trace ID** for the whole request so you can follow it from question to action. OpenTelemetry keeps a [GenAI naming standard](https://github.com/open-telemetry/semantic-conventions-genai); it moved to its own repository, so older links are out of date.

> **Careful:** logs then contain private data. Mask secrets, limit readers, and set an end date.

## Pipeline

```mermaid
flowchart LR
    A[App and agent] --> C[Collector]
    G[Gateway and policy] --> C
    S[Sandbox system events] --> C
    C --> M[Mask secrets]
    M --> D[(Log store)]
    D --> R[Detection rules]
    R --> P[Person on call]
    R --> K[Automatic stop]
```

Collect **sandbox** events too. An agent that has been fooled may describe its actions wrongly; the operating system will not.

## Ten detections to build first

| # | Signal | Likely meaning | ATLAS |
|---|---|---|---|
| 1 | Reads outside content, then sends data to a new address | Injection and theft | AML.T0086 |
| 2 | Tool used that this agent has never used | Hijack | AML.T0053 |
| 3 | Canary string appears in output or traffic | Confirmed leak | AML.T0056 |
| 4 | Answer contains a link or image with long encoded text | Data hidden in a URL | AML.T0086 |
| 5 | Tool description changed since approval | Rug pull | AML.T0109 |
| 6 | Memory written right after reading web or email | Memory poisoning | AML.T0080.000 |
| 7 | Many denied tool calls in a row | Probing | AML.T0053 |
| 8 | Agent settings or rule file edited | Trying to stay | AML.T0081 |
| 9 | Token use far above this user's normal | Abuse or runaway loop | AML.T0034 |
| 10 | Many similar, structured questions from linked accounts | Model copying | AML.T0024.002 |

### Example rule, in plain logic

```text
WHEN   in one session
  an event  tool.source_trust == "untrusted"
  THEN an event  tool.kind == "send" AND destination NOT IN known_destinations
  within 10 minutes
THEN   severity = high, pause the session, alert a person
EXCEPT destinations on the reviewed allowlist
```

Run any new rule on a week of old logs first. If it fires 200 times a day, people will ignore it.

## Incident playbooks

### Agent hijacked by injection

| When | Do |
|---|---|
| **0 to 15 min** | Pause the agent. Cancel its tokens. **Do not delete anything** |
| **15 to 60 min** | Save traces, memory, prompts and tool list. Find the bad content. Who else received it? |
| **1 to 24 h** | List every action taken. Undo what you can. Change every secret it could reach. Clean memory and vectors |
| **After** | Close the path, not the phrase. Add a test. Tell the people affected |

### Data leaked in an answer
Stop the feature, find every user who could have seen it, fix the access filter, check logs and caches, then talk to your legal team about notices.

### Bad model, package or skill
Block it, list where it ran, treat those machines and keys as exposed, rebuild from a clean version, and pin the good one.

### Sudden huge bill
Cancel the key, turn on the cap, look for the leak (often a public repository), check what else the key could do.

## Lesson from a real case

When Hugging Face was [breached in July 2026](https://huggingface.co/blog/security-incident-july-2026), the team used AI to rebuild the story from more than 17,000 events, in hours. But commercial AI services refused to help, because the logs contained real attack code. They used an open model on their own servers.

**So:** choose and test a self-hosted model for incident work *before* you need it.

## Metrics that mean something

| Metric | Why |
|---|---|
| Time to detect, time to stop | The main goal |
| Share of tool calls that are fully traced | You cannot investigate what you did not log |
| Share of red team attacks detected | Honest score for your rules |
| False alarms per day | Predicts whether people will keep looking |
| Time to cut off an agent | Practise it, then time it |

## Evidence to keep

Model name and exact version · full prompt as sent · settings · tool list and descriptions at that moment · retrieved documents · memory before and after · system events. Without the model version and the retrieved text, you usually cannot repeat what happened.

## Sources

[MITRE ATLAS data 5.6.0](https://github.com/mitre-atlas/atlas-data) · [State-transfer auditing](https://arxiv.org/abs/2611.23346) · [ROGUE-AI replication study](https://arxiv.org/abs/2611.26553) · [Sigma rules](https://github.com/SigmaHQ/sigma) · [Falco](https://github.com/falcosecurity/falco)

---

<sub>⬅️ [AI Red Teaming](../11-ai-red-teaming/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [AI Governance](../13-ai-governance/README.md) ➡️</sub>
