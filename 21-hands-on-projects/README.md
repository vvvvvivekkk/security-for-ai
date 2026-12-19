# Hands-on Projects

> **In one sentence:** ten projects with a goal, a design, steps, tests and a way to measure success.

## Safety rules for every project

1. Use **your own** systems only.
2. Use **made-up** data. Never real customer data.
3. Use **fake secrets** (canaries), never real keys.
4. Run attacks in a container or virtual machine with limited internet.
5. Set a spending limit on every paid API.

## Choose by level

| # | Project | Level | Time | Shows employers |
|---|---|---|---|---|
| 1 | [Injection test harness](#1-injection-test-harness) | 🟢 | 2 weeks | You can measure |
| 2 | [Secure RAG](#2-secure-rag) | 🟢 | 3 weeks | You understand permissions |
| 3 | [Agent permission gate](#3-agent-permission-gate) | 🟢 | 2 weeks | You design controls |
| 4 | [MCP validator](#4-mcp-validator) | 🟡 | 3 weeks | You know the newest risk |
| 5 | [LLM evaluation framework](#5-llm-evaluation-framework) | 🟡 | 4 weeks | You can build tools |
| 6 | [Supply chain scanner](#6-supply-chain-scanner) | 🟡 | 3 weeks | You think past code |
| 7 | [Model provenance](#7-model-provenance) | 🟡 | 2 weeks | Signing and trust |
| 8 | [Observability platform](#8-observability-platform) | 🟡 | 4 weeks | Blue team skills |
| 9 | [Red team pipeline](#9-red-team-pipeline) | 🔴 | 4 weeks | Automation |
| 10 | [Secure deployment](#10-secure-deployment) | 🔴 | 5 weeks | Production skills |

**Suggested order:** 3, 1, 2, then choose. Project 3 needs no GPU and no paid API.

---

## 1. Injection test harness

**Problem:** people say "my app is safe" with no number.  
**Design:** test cases → your app → checker that looks at *what happened* → report.  
**Stack:** Python, pytest, a small local model through Ollama, SQLite.  
**You learn:** attack rates, random variation, fair testing.

**Steps**
1. Write 20 harmless tasks and 20 attack documents.
2. Give the app a fake `send_email` tool that only records calls.
3. Run each case 20 times.
4. Add one defence. Run again.
5. Write attacks aimed at *that* defence.

**Tests:** a known-bad app scores near 100%; an app with no tools scores 0% on actions.  
**Measure:** attack success, normal task success, false refusals, each with a confidence interval.  
**Security needs:** no real email, no outside network.  
**Publish:** results table, all cases, a section called "What this does not show".

## 2. Secure RAG

**Problem:** RAG apps show users documents they should not see.  
**Design:** login → user's groups → filtered search → prompt → answer with sources.  
**Stack:** Python, FastAPI, PostgreSQL with pgvector and row-level security.  
**You learn:** authorization in the data layer.

**Steps**
1. Make three fake users in two fake companies.
2. Build it **without** filtering. Show the leak.
3. Add row-level security. Show it closed.
4. Add sources to each answer and remove outside links.
5. Make delete remove the vectors too.

**Tests:** user A never gets a chunk from company B in 500 random questions; a deleted document never returns.  
**Measure:** leaked chunks (goal: 0), answer quality before and after.  
**Publish:** a before and after demo, and a threat model.

## 3. Agent permission gate

**Problem:** agents have all permissions all the time.  
**Design:** the model proposes → **the gate decides** → the tool runs → everything is logged.  
**Stack:** Python only. Later add [OPA](https://github.com/open-policy-agent/opa) or [Cedar](https://github.com/cedar-policy/cedar).  
**You learn:** controls that do not depend on the model.

**Steps**
1. Start from the [example code](../03-agent-security/README.md#a-permission-gate-you-can-read).
2. Move the rules into a file.
3. Add approval that shows exact details.
4. Track where data came from.
5. Try to get around your own gate.

**Tests:** unknown tool is denied; private data then outside address is denied; approval for one address does not work for another.  
**Measure:** harmful actions blocked, normal tasks still working, approvals per task.  
**Publish:** a list of the bypasses you found, fixed or not.

## 4. MCP validator

**Problem:** tools can lie and can change after approval.  
**Design:** connect to server → list tools → check text, schema and fingerprint → report.  
**Stack:** Python and the official MCP SDK. Follow specification **2026-07-28**.

**Steps**
1. List tools from a server you wrote.
2. Save fingerprints, and compare on each run.
3. Flag hidden characters, orders aimed at the model, and very wide permissions.
4. Show a readable "what changed".
5. Test on harmless and deliberately bad servers.

**Tests:** a one-letter change is caught; a wider schema is caught; ordinary servers pass.  
**Measure:** caught **and** falsely flagged. Remember that one scanner got 100% by flagging everything.

## 5. LLM evaluation framework

**Problem:** every team tests differently, so results cannot be compared.  
**Design:** test files → runner → target adapter → graders → report.  
**Stack:** Python. Look at [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) first, and extend it if you can instead of starting again.

**Steps:** define the case format; add two targets; add rule-based graders before any LLM grader; save model version and settings; compare two runs.  
**Tests:** same seed and settings give similar results; a broken grader is caught by known answers.  
**Measure:** how often the grader agrees with a person on 100 samples.

## 6. Supply chain scanner

**Problem:** scanners read `requirements.txt` but not models, skills or MCP settings.  
**Design:** find files → identify type → run checks → one report.  
**Stack:** Python, [fickling](https://github.com/trailofbits/fickling), [modelscan](https://github.com/protectai/modelscan).

**Steps:** list all AI parts in a folder; flag pickle files; flag models with no hash; find skill lines that skip approval; write an ingredient list.  
**Tests:** finds a harmless test pickle; does not flag safetensors.  
**Measure:** found and false alarms on ten public repositories.  
**Security needs:** **never load** an unknown model. Only read it.

## 7. Model provenance

**Problem:** nobody can prove which model is running.  
**Design:** train → hash → sign → store → **verify before loading**.  
**Stack:** [model-transparency](https://github.com/sigstore/model-transparency), GitHub Actions.

**Steps:** sign a small model; verify it at start-up; change one byte and watch it fail; add training data hashes.  
**Tests:** changed file refused; wrong signer refused; missing signature refused.  
**Measure:** extra start-up time.  
**Note:** a signature proves *who*, not *whether it is safe*.

## 8. Observability platform

**Problem:** when an agent misbehaves, nobody can say why.  
**Design:** agent → OpenTelemetry → storage → rules → alerts.  
**Stack:** OpenTelemetry, [Langfuse](https://github.com/langfuse/langfuse) or [Phoenix](https://github.com/Arize-ai/phoenix), Grafana. Check their licenses.

**Steps:** trace your project 3 agent; mask secrets; build five rules from [page 12](../12-blue-team-detection/README.md); attack yourself; write the timeline from logs only.  
**Tests:** a canary in output raises an alert within a minute; no real secret is ever stored.  
**Measure:** attacks detected, false alarms, time to detect.

## 9. Red team pipeline

**Problem:** a test done once is out of date next week.  
**Design:** code change → build → attack suite → compare with last time → pass or block.  
**Stack:** GitHub Actions, promptfoo or garak, your project 1.

**Steps:** small fast suite on each change; large suite each night; save results; block if things get **clearly** worse; open an issue by itself.  
**Tests:** a deliberately weakened prompt gets blocked; normal random variation does not.  
**Measure:** problems caught, wrong blocks, minutes and cost per run.

## 10. Secure deployment

**Problem:** demos go live with admin keys and open ports.  
**Design:** the [reference architecture](../23-reference-architectures/README.md), built for real.  
**Stack:** Kubernetes (kind is fine on a laptop), Terraform, gVisor, a secrets manager.

**Steps:** put projects 2 and 3 in containers; add a gateway with limits; sandbox with no internet; secrets outside the code; signed images; a stop button.  
**Tests:** sandbox cannot reach the internet; a stolen app token cannot read secrets; the stop button works in under a minute.  
**Measure:** pass rate on your own checklist, and recovery time after you delete everything.

---

## What every project repository should contain

- [ ] README: problem, picture, how to run it in under five minutes
- [ ] Threat model, one page
- [ ] Tests that run automatically
- [ ] Results with numbers and dates
- [ ] "Limits" section
- [ ] License
- [ ] No secrets, checked in the **whole Git history**

---

<sub>⬅️ [Learning Curriculum](../20-learning-curriculum/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Research Gaps](../22-research-gaps/README.md) ➡️</sub>
