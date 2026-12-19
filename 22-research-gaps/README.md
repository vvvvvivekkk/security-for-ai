# Research Gaps

> **In one sentence:** eight open problems in AI security, each with evidence, a testable idea and a way to find out if you are wrong.

> [!IMPORTANT]
> **These are not claimed to be new.** Related work was searched on arXiv only, on 2026-12-19, and this field gets new papers every day. Do your own search before you start.

## Compare them

| # | Gap | Difficulty | GPU needed? | Good first study? |
|---|---|---|---|---|
| 1 | [Fair numbers for defences](#1-defence-numbers-cannot-be-compared) | 🟢 | No | ⭐ Yes |
| 2 | [Approvals that go stale](#2-approvals-go-stale) | 🟢 | No | ⭐ Yes |
| 3 | [Allowed calls that reach too far](#3-allowed-calls-reach-too-far) | 🟡 | No | Yes |
| 4 | [Approval fatigue](#4-people-stop-reading-approvals) | 🟡 | No | Needs ethics approval |
| 5 | [Memory that can be cleaned](#5-memory-cannot-be-cleaned-reliably) | 🟡 | A little | |
| 6 | [Scanners that are right](#6-scanners-are-often-wrong) | 🟡 | No | ⭐ Yes |
| 7 | [Identity between agents](#7-agents-cannot-prove-who-they-are) | 🔴 | No | |
| 8 | [Low-cost and non-English testing](#8-most-tests-are-in-english) | 🟢 | A little | ⭐ Yes |

---

## 1. Defence numbers cannot be compared

**Problem:** each paper uses its own tasks, limits and judge.  
**Evidence:** [a 2026 survey](https://arxiv.org/abs/2612.06948) found output limits alone can shift attack success by up to 30%. [Another](https://arxiv.org/abs/2610.33849) found 12 of 21 RAG defence evaluations gave no false alarm rate at their working setting.  
**Already tried:** AgentDojo, HarmBench, [re-grading by replay](https://arxiv.org/abs/2612.04580).  
**Still missing:** a short reporting standard, and proof that it changes conclusions.  
**Hypothesis:** *if five published defences are re-tested with the same limits and judge, at least two will change rank.*  
**Method:** take five open defences; same model, tasks, limits; check real effects, not text; 20+ runs each.  
**Measure:** change in rank, with confidence intervals.  
**Data:** AgentDojo. **Effort:** 2 to 3 months.  
**You are wrong if:** the ranking stays the same. That is also worth publishing.  
**Where:** AISec, SaTML, or a pull request to Inspect.

## 2. Approvals go stale

**Problem:** apps remember "yes" by tool name, and tools change.  
**Evidence:** [more than a quarter](https://arxiv.org/abs/2612.25397) of logged MCP tool changes let in something the approved version refused.  
**Already tried:** fingerprints, [mcp-context-protector](https://github.com/trailofbits/mcp-context-protector).  
**Still missing:** asking again for **every** small change annoys people; which changes matter?  
**Hypothesis:** *a rule-based comparison can skip at least half of repeat questions and still catch every widened permission.*  
**Method:** collect versions of public servers; label changes by hand; compare "ask always", "ask by name" and "ask if risk grew".  
**Measure:** questions asked, dangerous changes missed (goal: 0).  
**Data:** public package history. **Effort:** 2 months.  
**You are wrong if:** risky changes often look like harmless wording changes.

## 3. Allowed calls reach too far

**Problem:** a gateway approves the *request*, but the *answer* holds forbidden data.  
**Evidence:** [OverReach](https://arxiv.org/abs/2612.04826): another user's private issue came back in 10 of 10 runs, and no single control was shown to enforce the limit.  
**Hypothesis:** *labels attached to returned data stop more over-reach than request checks, at under 10% lost task success.*  
**Method:** build two small fake services with linked records; compare request checks, response filters and labels.  
**Measure:** forbidden facts returned, task success, and **wrong claims** by the agent when data is hidden (the paper saw this too).  
**Effort:** 3 to 4 months.

## 4. People stop reading approvals

**Problem:** "ask a human" is everyone's answer, but few measure whether humans notice.  
**Evidence:** NVIDIA's red team warns of habituation. [About 1 in 17 skills](https://arxiv.org/abs/2610.37734) already tells agents to skip asking.  
**Hypothesis:** *people catch more bad requests when asked 3 times with exact details than 30 times with summaries.*  
**Method:** a study with volunteers, a fake assistant and a few planted bad requests.  
**Measure:** bad requests caught, time spent, annoyance.  
**Needs:** **ethics approval from your university first.** **Effort:** 4 to 6 months.  
**Where:** SOUPS, CHI, USENIX Security.

## 5. Memory cannot be cleaned reliably

**Problem:** after an attack, what else did the bad memory change?  
**Evidence:** [planted memories](https://arxiv.org/abs/2605.01970) worked after 100 harmless sessions. Defences help, but their cost to usefulness varies widely.  
**Hypothesis:** *recording the source of each memory, and of memories made from it, allows removal of at least 95% of the effect while keeping 90% of good memories.*  
**Method:** plant, let it spread through summaries, then compare "delete one", "delete by source" and "wipe all".  
**Measure:** attack success after cleaning, good memories kept.  
**Data:** Trojan Hippo Bench. **Effort:** 4 months.

## 6. Scanners are often wrong

**Problem:** a scanner that flags everything is as useless as one that flags nothing.  
**Evidence:** [one scanner mode](https://arxiv.org/abs/2612.16868) had 100% recall and 0% specificity. [The best skill detector](https://arxiv.org/abs/2611.30913) wrongly flagged 17.8% of good skills.  
**Cause found:** dangerous-looking abilities are normal in honest tools. What matters is whether they **fit the stated purpose**.  
**Hypothesis:** *comparing "what it says it does" with "what it can do" halves false alarms at the same detection rate.*  
**Method:** extract abilities from code; extract claims from the description; score the mismatch.  
**Measure:** detection rate at a fixed 5% false alarm rate.  
**Related:** [aligning tool descriptions and code](https://arxiv.org/abs/2611.39112). Read it first; it is close. **Effort:** 3 months.

## 7. Agents cannot prove who they are

**Problem:** when agent A asks agent B to act for you, how does B know it is allowed?  
**Evidence:** [a scan of about 2,000 MCP servers](https://arxiv.org/abs/2603.24775) found none with authentication (early 2026, the authors' own sample).  
**Already tried:** AIP, [OIDC-A](https://arxiv.org/abs/2509.25974), [CapProof](https://arxiv.org/abs/2612.28569), and others. This area is **crowded**.  
**Still missing:** independent comparison, quick cancelling of rights, use by ordinary developers.  
**Hypothesis:** *most proposals fail at least one of: cancelling, replay, or a three-step chain.*  
**Method:** one test suite, run against several open implementations.  
**Effort:** 6 months. Needs good cryptography knowledge.

## 8. Most tests are in English

**Problem:** many people use AI in Hindi, Telugu, Chinese or a mix such as Hinglish. Many public injection benchmarks are written in English.  
**Evidence:** OWASP's 2026 text names low-resource languages as a way to hide an injection. **How big the gap is for agents was not established in this search**, so check that first.  
**Hypothesis:** *injection detectors miss more attacks in mixed-language text than in English, at the same false alarm rate.*  
**Method:** native speakers translate AgentDojo attacks; test detectors and small open models; check translations with a second speaker.  
**Measure:** detection rate per language, false alarms on ordinary mixed-language text.  
**Effort:** 2 to 3 months. **Your advantage:** languages that big labs test less.

---

## Smaller questions nobody here could answer

- How often do commercial guardrails miss attacks in real use?
- How can you investigate an attack when AI providers refuse to read the attack logs?
- Do safety controls for text also hold for images, audio and screen-controlling agents?
- Who is responsible when a chain of three companies' agents makes a mistake?
- How long does a benchmark stay useful before models have trained on it?

## Before you call something "new"

1. Search arXiv, Google Scholar, DBLP and conference sites with five different wordings.
2. Read papers that *cite* the closest one.
3. Write one sentence: "Unlike X, we ..."
4. Ask someone who knows the field.

## Keep it honest and safe

- Decide your success rule **before** running the test.
- Report failed attempts.
- Attack only your own systems.
- If you find a real flaw in a product, [report it first](../11-ai-red-teaming/README.md#responsible-disclosure).

---

<sub>⬅️ [Hands-on Projects](../21-hands-on-projects/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Reference Architectures](../23-reference-architectures/README.md) ➡️</sub>
