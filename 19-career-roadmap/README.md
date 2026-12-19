# Career Roadmap

> **In one sentence:** what real job posts ask for, how that differs from common advice, and how a beginner can get there.

## How this was made

On **2026-12-19**, the public job boards of nine companies were read: Anthropic, CoreWeave, Cloudflare, Stripe, Databricks, Scale AI, Figma, HiddenLayer and Datadog. That gave **86 different security engineering and research posts** after removing sales, management and building-security jobs.

**Limits:** a small sample, mostly US tech companies that use the same job board software. 31 of the 86 come from one company. It shows patterns, not the whole market. Word counts were done by script, so treat them as approximate.

## What the 86 posts mention

| Skill | Posts | Share |
|---|---|---|
| **Python** | 52 | 60% |
| **Go** | 36 | 42% |
| **Kubernetes** | 31 | 36% |
| **Threat modeling** | 26 | 30% |
| LLMs | 26 | 30% |
| AWS, GCP or Azure | 25 | 29% |
| AI agents | 25 | 29% |
| Detection or SIEM | 23 | 27% |
| Red teaming or pentesting | 21 | 24% |
| Infrastructure as code | 19 | 22% |
| Rust | 17 | 20% |
| Sandboxing or isolation | 14 | 16% |
| TypeScript or JavaScript | 13 | 15% |
| CVEs, bug bounty or CTF | 13 | 15% |
| C or C++ | 11 | 13% |
| IAM | 11 | 13% |
| Prompt injection | 9 | 10% |
| OSCP, CISSP or similar | 6 | 7% |

### What this tells you

1. **Security engineering comes first.** Python, cloud and threat modeling appear far more than "prompt injection".
2. **Certificates matter less here than people say.** 7% mention one. Public proof of work (CVEs, bug bounty, CTF) is mentioned twice as often. Other employers, such as banks, governments and consultancies, may differ.
3. **Almost all posts want experience.** In the posts that gave a number of years, the middle value was about 7. Only **two** of 86 were clearly for students or new graduates.

That last point is hard news, so here is the honest version: **AI security is usually a second job, not a first one.** The common way in is software, cloud, general security or ML, then a move across.

## Role by role

"Must" and "Nice" come from real posts. The link is the evidence.

| Role | Must have | Nice to have | Evidence |
|---|---|---|---|
| **AI Red Teamer** | 3+ years pentesting with 1 on AI; attack techniques for ML; Python; PyTorch, TensorFlow or Keras | | [HiddenLayer](https://job-boards.greenhouse.io/hiddenlayer/jobs/5327751007) |
| **AI Security Research and Red Team Engineer** | 4+ years offensive or application security; LLMs, coding agents, injection; MITRE ATT&CK | | [Cloudflare](https://boards.greenhouse.io/cloudflare/jobs/8097321?gh_jid=8097321), USD 166,000 to 208,000 for New York |
| **Red Team Engineer, Safeguards** | Web security, jailbreaks and agent testing, automation, **public work** | Adversarial ML, anti-fraud | [Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/5501564008) |
| **Application Security Engineer** | Cloud and containers; production code; threat modeling | 7+ years; securing agents | [Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/4502508008) |
| **Product Security Engineer, AI** | 12+ years; expert in two areas, one of which can be AI security | | [Databricks](https://databricks.com/company/careers/open-positions/job?gh_jid=8614587002) |
| **Product Security Engineer** | Product security; Node, TypeScript, Python or Kubernetes; AWS | Certificates "are a plus" | [Scale AI](https://job-boards.greenhouse.io/scaleai/jobs/4643029005) |
| **AI Platform Security Engineer** | Python plus Rust, C++ or Go; distributed systems; Linux and containers | ML training systems, sandboxing | [Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/5458420008) |
| **Agent Security Architect** | Agent identity, sandboxing, policy, audit logs at platform scale | | [Databricks](https://databricks.com/company/careers/open-positions/job?gh_jid=8612865002) |
| **Security Software Engineer for AI tools** | TypeScript, Rust, Go or C/C++; depth in sandboxing, OS or app security | 8+ years; prompt injection | [Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/5501749008) |
| **Detection Engineer** | 3+ years software, or 5+ years detection or response; cloud; SIEM or EDR | Kubernetes, Python, SQL | [Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/4982193008) |
| **ML / Research Engineer, Safeguards** | 4+ years ML or research; Python; ML systems | Adversarial ML, classifiers | [Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/4949336008) |
| **AI Governance and Risk** | 8+ years in security risk and compliance; non-human identity | LLM agent knowledge | [Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/5443871008) |
| **New graduate security engineer** | Degree in progress; some coding; attacker mindset | Security coursework | [Stripe, Dublin](https://stripe.com/jobs/search?gh_jid=8257892) (this post asks for graduation by summer 2026) |
| **PhD intern, security** | 4th or 5th year PhD; one strong security area | Top conference papers | [Figma](https://boards.greenhouse.io/figma/jobs/6238015004?gh_jid=6238015004) |

**AI Security Consultant** was in the plan, but no post in this sample matched, so nothing is claimed.

## Four ways in

```mermaid
flowchart LR
    A[Software developer] -->|learn app security| X((AI security))
    B[Security analyst or tester] -->|learn LLMs and Python| X
    C[ML engineer] -->|learn threat modeling| X
    D[Student] -->|first job in A, B or C<br/>plus public projects| X
```

| You are | Your advantage | Your gap | First project |
|---|---|---|---|
| Developer | You can build | Thinking like an attacker | Secure a RAG app and write its threat model |
| Security person | You can break | How models work | Red team an open model with garak |
| ML person | You understand models | Systems and permissions | Build an agent permission gate |
| Student | Time | Experience | One small, complete, honest project per month |

## A portfolio that gets read

Hiring posts ask for a *public body of work*. Aim for:

1. **One thing you built**, with tests and a threat model.
2. **One thing you broke**, with permission, written up clearly.
3. **One thing you measured**, with numbers and limits.
4. **One contribution** to a tool people use.

Three good projects beat thirty copied ones. Be ready to explain every line. If AI helped you write it, say so and make sure you understand it.

## Skills by stage

| Stage | Prove it by |
|---|---|
| **0 to 3 months** | Python scripts, Linux, Git, first ten PortSwigger labs |
| **3 to 6 months** | Built a small RAG app and an agent |
| **6 to 9 months** | Attacked both, fixed both, wrote it up |
| **9 to 12 months** | One open source contribution, one measured study |
| **After** | Job in a nearby field, or a research application |

The [curriculum](../20-learning-curriculum/README.md) explains each stage.

---

<sub>⬅️ [Security Incidents](../18-security-incidents/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Learning Curriculum](../20-learning-curriculum/README.md) ➡️</sub>
