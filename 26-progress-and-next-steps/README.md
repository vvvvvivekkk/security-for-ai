# Progress and Next Steps

> **In one sentence:** what is done, what is not, and two plans to follow: 90 days and 12 months.

## Honest status, 19 December 2026

This is **version 1**. It is a checked first pass, not a finished research programme.

| What was planned | What was done |
|---|---|
| 15 separate research agents | One research pass covering all 15 scopes |
| 50 repositories, then more | 95 checked for existence, license and last commit. Issues, pull requests and code quality **not** reviewed |
| Papers with full analysis | 104 checked by title, author, date and abstract. 9 summarised in detail. **Full texts not read** |
| US universities | 15 documented; 4 pages blocked automated reading |
| Companies | 14, from their public pages |
| Job market | 86 posts from 9 companies, mostly US tech |
| Architectures | 5 designs, **not deployed** |
| Projects | 10 specifications, **not built** |
| Research gaps | 8, checked on arXiv only |

## Task register

| ID | Area | Status | Confidence | Remaining work |
|---|---|---|---|---|
| 01 | [Landscape](../01-ai-security-landscape/README.md) | COMPLETED | High | Refresh every quarter |
| 02 | [Repositories](../14-github-repositories/README.md) | NEEDS_VALIDATION | High on facts, medium on quality | Install and try the top 10 |
| 03 | [Papers](../15-academic-papers/README.md) | IN_PROGRESS | High on details, medium on analysis | Read full texts; search DBLP and IEEE |
| 04 | [Universities](../16-universities-and-labs/README.md) | IN_PROGRESS | High where confirmed | Dartmouth, Michigan, CyLab, USC; deadlines |
| 05 | [Companies](../17-company-research/README.md) | COMPLETED | Medium | Read longer reports |
| 06 | [LLM security](../02-llm-security/README.md) | COMPLETED | High | |
| 07 | [Agents](../03-agent-security/README.md) and [MCP](../04-mcp-security/README.md) | COMPLETED | High | Watch the MCP specification |
| 08 | [ML](../06-adversarial-ml/README.md), [model](../07-model-security/README.md), [privacy](../08-ai-privacy/README.md) | COMPLETED | High | Add notebooks |
| 09 | [Red teaming](../11-ai-red-teaming/README.md) | COMPLETED | High | Add a sample report |
| 10 | [Cloud](../10-cloud-infrastructure/README.md) | COMPLETED | Medium | Test the Kubernetes example |
| 11 | [Blue team](../12-blue-team-detection/README.md) | COMPLETED | Medium | Test rules on real logs |
| 12 | [Careers](../19-career-roadmap/README.md) | NEEDS_VALIDATION | Medium | More regions and employers |
| 13 | [Curriculum](../20-learning-curriculum/README.md) | COMPLETED | Medium | Feedback from learners |
| 14 | [Projects](../21-hands-on-projects/README.md) | IN_PROGRESS | Medium | Build them |
| 15 | [Research gaps](../22-research-gaps/README.md) | NEEDS_VALIDATION | Medium | Wider literature search |

---

## 90-day plan

About 10 to 12 hours a week, for someone who knows a little Python. If you do not, take [levels 0 and 1](../20-learning-curriculum/README.md) first.

### Days 1 to 30: understand
| Week | Do | Finish with |
|---|---|---|
| 1 | Foundations pages. First 5 PortSwigger labs | Notes in your own words |
| 2 | 10 more labs. Read [LLM security](../02-llm-security/README.md) | One-page threat model of an app you use |
| 3 | Build a small RAG app | It answers with sources |
| 4 | Read paper 1. Attack your app | List of what worked |

**Check:** can you explain indirect prompt injection to a non-technical friend?

### Days 31 to 60: build
| Week | Do | Finish with |
|---|---|---|
| 5 | [Agents](../03-agent-security/README.md). Run the permission gate | It works on your laptop |
| 6 | [Project 3](../21-hands-on-projects/README.md#3-agent-permission-gate) | Gate with tests |
| 7 | [MCP](../04-mcp-security/README.md). Scan your own tools | List of risks on your laptop |
| 8 | [Project 1](../21-hands-on-projects/README.md#1-injection-test-harness), part one | 20 tasks, 20 attacks |

**Check:** does your gate hold when you *force* the model to misbehave?

### Days 61 to 90: prove
| Week | Do | Finish with |
|---|---|---|
| 9 | Run the harness, 20 runs per case | A results table |
| 10 | Papers 3 and 6. Attack your own defence | Before and after numbers |
| 11 | Write it up, with limits | A public post |
| 12 | Fix one documentation problem in an open source tool | Your first pull request |
| 13 | Rest, review, choose a direction | A plan for the next 90 days |

**Check:** can a stranger repeat your result from your README?

---

## 12-month plan

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %b
    section Learn
    Foundations and LLM security  :a1, 2027-01-01, 90d
    Cloud and adversarial ML      :a2, after a1, 90d
    section Build
    Gate and test harness         :b1, 2027-02-01, 60d
    Secure RAG and MCP validator  :b2, 2027-04-01, 90d
    Deployment and monitoring     :b3, 2027-07-01, 90d
    section Contribute
    Small pull requests           :c1, 2027-04-01, 120d
    One real feature              :c2, after c1, 90d
    section Research
    Repeat a published result     :d1, 2027-07-01, 75d
    Own study and write-up        :d2, after d1, 100d
```

| Quarter | Goal | Evidence |
|---|---|---|
| **1** | The 90-day plan | One measured project |
| **2** | Cloud, RAG, MCP, [levels 3 and 8](../20-learning-curriculum/README.md) | Two more projects, two small pull requests |
| **3** | Run it like production; repeat a paper | Deployed system, public replication |
| **4** | One study from the [gaps list](../22-research-gaps/README.md); apply for jobs or programmes | Preprint or long post; applications sent |

### Once a month, ask
1. What can I do now that I could not do last month?
2. What did I finish, not only start?
3. What did I get wrong?

---

## What to add next to this repo

1. Working code for projects 1 and 3
2. Notes from full readings of the eight starter papers
3. A monthly check of repository dates
4. Job posts from India, Taiwan, Singapore and Europe

## Unanswered questions

- Which of the 95 tools are really good in daily use?
- How do open detectors perform on Indian languages and mixed text?
- Which parts of the NIST 2.0 draft will survive public comment?
- How many AI agent incidents are never made public?

---

<sub>⬅️ [Bibliography](../25-bibliography/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md)</sub>
