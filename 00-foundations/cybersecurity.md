# Cybersecurity Basics

> **In one sentence:** the small set of ideas that every security topic, AI included, is built from.

## The three goals

| Goal | Question | Broken when... |
|---|---|---|
| **Confidentiality** | Can only the right people see it? | Customer data leaks |
| **Integrity** | Can only the right people change it? | Someone edits a bank balance |
| **Availability** | Does it work when needed? | The site is knocked offline |

Together they are called the **CIA triad**. Ask these three questions about any system.

## Words you must know

| Term | Meaning | Everyday picture |
|---|---|---|
| **Asset** | Something worth protecting | The jewellery |
| **Threat** | Something that could cause harm | A burglar |
| **Vulnerability** | A weakness | An unlocked window |
| **Exploit** | Using the weakness | Climbing through it |
| **Risk** | How likely, times how bad | Worth fixing today, or not? |
| **Control** (or mitigation) | What you do about it | A lock, an alarm |
| **Attack surface** | Every place an attacker can touch | All the doors and windows |
| **Trust boundary** | Where trusted meets untrusted | Your front door |

## Authentication or authorization?

People mix these up all the time.

- **Authentication**: who are you? (login)
- **Authorization**: what are you allowed to do? (permissions)

Many AI agent problems are *authorization* problems. The agent is logged in correctly, but it is allowed to do far too much.

## The most important bug pattern: injection

**Injection** happens when a system mixes *instructions* with *data* and then cannot tell them apart.

```python
# Dangerous: user text becomes part of the command
query = "SELECT * FROM users WHERE name = '" + user_input + "'"
```

If someone types `' OR '1'='1`, the database treats it as a command and returns everyone.

The fix is to keep the two separate:

```python
# Safe: the database knows user_input is only data
cursor.execute("SELECT * FROM users WHERE name = ?", (user_input,))
```

**Remember this.** Prompt injection is the same bug in AI, and the bad news is that no equally clean fix exists for it. That one fact explains most of AI security.

## Five principles that solve most problems

1. **Least privilege**: give only the access that is needed.
2. **Defence in depth**: use several layers, because each one will fail sometimes.
3. **Secure by default**: the safe choice should need no effort.
4. **Never trust input**: check everything that crosses a trust boundary.
5. **Assume breach**: plan for the day a layer fails.

## Threat modeling in four questions

**Threat modeling** means thinking about attacks before they happen.

1. What are we building?
2. What can go wrong?
3. What will we do about it?
4. Did we do a good job?

A drawing with boxes, arrows and trust boundaries is enough to start.

## Check yourself

- [ ] I can explain the CIA triad using an app on my phone.
- [ ] I can say whether "a user opened another user's invoice" is an authentication or authorization failure. *(Authorization.)*
- [ ] I can explain why SQL injection works and how to stop it.

## Go deeper

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): free lessons with real practice labs
- [Security Engineering](https://www.cl.cam.ac.uk/archive/rja14/book.html) by Ross Anderson: the classic book, with chapters online
- [CS 161](https://cs161.org/) at UC Berkeley: course notes

---

<sub>⬅️ [Computer Science Basics](computer-science.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Machine Learning Basics](machine-learning.md) ➡️</sub>
