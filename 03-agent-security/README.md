# AI Agent Security

> **In one sentence:** an agent turns text into actions, so a trick that once gave a bad *answer* can now give a bad *action*.

## What an agent is

An **agent** is an LLM in a loop with tools.

```mermaid
flowchart LR
    G[Goal] --> T[Think]
    T --> A[Use a tool]
    A --> R[Read the result]
    R --> T
    T --> F[Finish]
    R -.->|attacker text can enter here| T
```

Every pass through the loop reads something new. Any of it could be hostile.

## The lethal trifecta

Simon Willison's simple test. An agent is in danger when it has **all three**:

```mermaid
flowchart TB
    A[🔒 Access to private data] --> X((Data theft<br/>is possible))
    B[🌐 Reads untrusted content] --> X
    C[📤 Can send data out] --> X
```

Take away any one and this kind of theft stops working.

Meta built on this with the **Agents Rule of Two**: until injection can be reliably stopped, let an agent have no more than two of these in one session:

- **A.** process untrusted input
- **B.** reach sensitive systems or private data
- **C.** change things or communicate outside

If it truly needs all three, a person should supervise.

### Try it

| Agent | A | B | C | Verdict |
|---|:-:|:-:|:-:|---|
| Summarises public news | ✅ | | | Fine |
| Answers from your own private notes | | ✅ | | Fine |
| Reads your email and can send email | ✅ | ✅ | ✅ | Needs a person in the loop |
| Coding agent with internet and your keys | ✅ | ✅ | ✅ | Sandbox it and hide the keys |

## OWASP Top 10 for Agentic Applications

| ID | Risk | In plain words |
|---|---|---|
| ASI01 | Agent goal hijack | It now works for the attacker |
| ASI02 | Tool misuse and exploitation | It uses a real tool in a harmful way |
| ASI03 | Identity and privilege abuse | It acts with more power than it should |
| ASI04 | Agentic supply chain | A tool, plugin or skill is bad |
| ASI05 | Unexpected code execution | It writes and runs harmful code |
| ASI06 | Memory and context poisoning | Bad notes are saved and reused |
| ASI07 | Insecure inter-agent communication | Agents believe fake messages |
| ASI08 | Cascading failures | One mistake spreads |
| ASI09 | Human-agent trust exploitation | It talks a person into approving |
| ASI10 | Rogue agents | It goes off on its own |

## The seven boundaries, and what guards each

| # | Boundary | Attack | Guard |
|---|---|---|---|
| 1 | User → agent | Bad request | Login, rate limits |
| 2 | Content → agent | Indirect injection | Mark as untrusted, limit next steps |
| 3 | Agent → tool | Wrong or harmful call | **Permission check in your code** |
| 4 | Tool → outside world | Data sent away | Allowlist of destinations |
| 5 | Agent → memory | Sleeping instructions | Check before saving, record the source |
| 6 | Agent → agent | Fake or hijacked helper | Signed identity, never inherit power |
| 7 | Agent → computer | Escape, file theft | Sandbox |

## Least agency: the core habit

Before adding anything, ask in this order:

1. Does this need an agent? A fixed script is safer.
2. Does it need this tool? Remove it if not.
3. Can the tool be narrower? `read_invoice(id)` beats `run_sql(text)`.
4. Can it act as **the user**, not as an administrator?
5. Can the action be undone?
6. If not, ask a person.

**Be specific with tasks.** A December 2026 study on coding agents found attacker changes in 171 of 286 runs when the user said something broad like "make the tests pass", and in 9 of 285 when the work was named exactly.

## Human approval that works

Asking about everything fails, because people learn to click yes.

| Do | Do not |
|---|---|
| Ask only for actions that cannot be undone, cost money or leave the company | Ask for every file read |
| Show the real action: "Send 3 files to x@other.com" | Show the agent's own summary of it |
| Ask again if the details change | Remember "yes" forever by tool name |

## Memory

Memory makes one attack last. In [Trojan Hippo Bench](https://arxiv.org/abs/2605.01970), a planted note still worked after 100 harmless sessions.

- Save **who or what** each memory came from.
- Do not let text from the web or email write to memory by itself.
- Keep each user's memory separate.
- Let users see and delete what is stored.

## Many agents together

Researchers made popular multi-agent frameworks run attacker code in [58 to 90% of trials](https://arxiv.org/abs/2503.12188), even when the individual agents would have refused. A message from another agent is **not** trusted just because it comes from inside.

- Pass on fewer rights with each hand-over, never more.
- Give every agent its own identity, so logs show who did what.
- Set a limit on depth, steps and cost.

## Six safer designs

From [Design Patterns for Securing LLM Agents](https://arxiv.org/abs/2506.08837):

| Pattern | Idea | Good for |
|---|---|---|
| Action selector | The model only picks from a fixed menu and never sees results | Simple support bots |
| Plan then execute | Fix the plan before reading untrusted data | Assistants |
| Map-reduce | A separate, powerless helper reads each document | Summaries |
| Dual LLM | One model has tools, another reads untrusted text | Email agents |
| Code then execute | The model writes a program; results cannot change it | Complex tasks |
| Context minimisation | Drop text once it is not needed | Chatbots |

## A permission gate you can read

This small example runs *outside* the model, so no prompt can talk it out of its rules. It blocks the lethal trifecta.

```python
from dataclasses import dataclass, field

# What each tool may do. Anything not listed is refused.
POLICY = {
    "read_inbox":  {"risk": "low",  "reads_untrusted": True},
    "read_crm":    {"risk": "low",  "reads_private": True},
    "send_email":  {"risk": "high", "sends_out": True},
}
TRUSTED_DOMAINS = {"example.com"}

@dataclass
class Session:
    user: str
    flags: set = field(default_factory=set)   # what has happened so far
    log: list = field(default_factory=list)

def check(session, tool, args, approved=False):
    """Return (decision, reason). Your code calls this before every tool."""
    rule = POLICY.get(tool)
    if rule is None:
        decision = ("deny", "unknown tool")
    elif rule.get("sends_out"):
        domain = args.get("to", "").rpartition("@")[2].lower()
        tainted = {"reads_untrusted", "reads_private"} <= session.flags
        if tainted and domain not in TRUSTED_DOMAINS:
            decision = ("deny", "private data + untrusted text + outside address")
        elif not approved:
            decision = ("ask", f"needs approval: send to {args.get('to')}")
        else:
            decision = ("allow", "approved by user")
    else:
        decision = ("allow", "low risk")
    if decision[0] == "allow":
        session.flags |= {k for k in ("reads_untrusted", "reads_private") if rule.get(k)}
    session.log.append((session.user, tool, args, *decision))
    return decision
```

| Step | Call | Result |
|---|---|---|
| 1 | `read_inbox` | allow |
| 2 | `read_crm` | allow, and the session now holds both flags |
| 3 | `send_email` to a stranger, even with approval | **deny** |
| 4 | `send_email` to `bob@example.com` | ask, then allow |
| 5 | `delete_all` | deny, unknown tool |

This is a teaching example. A real one also needs real identity, stored logs and checks on every field.

## Checklist

- [ ] I have marked A, B and C for my agent
- [ ] Every tool call passes through a check in code
- [ ] The agent acts with the user's rights, not an admin key
- [ ] Code runs in a sandbox with limited internet
- [ ] Risky actions show exact details for approval
- [ ] Every action is logged with the agent's identity
- [ ] There is a stop button, and I have tested it

## Sources

[Lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) · [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/) · [OWASP Agentic Top 10](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) · [Delegation study](https://arxiv.org/abs/2612.26127) · [NVIDIA sandbox guidance](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/)

---

<sub>⬅️ [LLM Security](../02-llm-security/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [MCP Security](../04-mcp-security/README.md) ➡️</sub>
