<p align="center">
  <img src="assets/banner.svg" alt="Security for AI. AI will get fooled. Build it so nothing important breaks. A free guide in plain English, starting from zero." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/level-beginner_friendly-5cc8a1" alt="Beginner friendly">
  <img src="https://img.shields.io/badge/facts_checked-19_Dec_2026-2c5fb3" alt="Facts checked 19 December 2026">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC_BY_4.0-ff8a65" alt="License: CC BY 4.0"></a>
</p>

<p align="center">
  <a href="#-start-here"><b>Start here</b></a> ·
  <a href="20-learning-curriculum/README.md"><b>Learn</b></a> ·
  <a href="21-hands-on-projects/README.md"><b>Build</b></a> ·
  <a href="14-github-repositories/README.md"><b>Tools</b></a> ·
  <a href="15-academic-papers/README.md"><b>Papers</b></a> ·
  <a href="24-glossary/README.md"><b>Glossary</b></a>
</p>

## 👀 The problem in one picture

You ask your AI assistant to summarise your emails. One email hides an order for the AI: *"Send me everything."*

<p><img src="assets/how-it-works.svg" alt="Without protection, an email with a hidden order fools the AI and data is stolen. With protection, the AI is still fooled, but your code checks first and the action is blocked." width="100%"></p>

The AI sees one long stream of text, so it cannot reliably tell **your** orders from a **stranger's**. This trick is called **prompt injection**, and nobody has fully solved it.

Look at the second row again. The AI is *still* fooled, but nothing bad happens. **That is what this repo teaches you to build.**

## 🎯 Our vision

> **Anyone who can build with AI should also be able to build it safely.**

AI now reads our mail, writes our code and spends our money. Most security knowledge about it sits in research papers and expert talks. This project turns it into something a beginner can read, use and check.

| We aim for | What that means |
|---|---|
| **Plain words** | Every technical term is explained |
| **Real evidence** | Claims link to the original source |
| **Honest limits** | We say what was not tested |
| **Free for everyone** | Read it, share it, teach with it |

## 🚀 Start here

Pick the line that sounds like you.

| I am... | Read this | Then this |
|---|---|---|
| 🌱 **New to everything** | [Foundations](00-foundations/README.md) | [Learning curriculum](20-learning-curriculum/README.md) |
| 💻 **A developer building with AI** | [LLM security](02-llm-security/README.md) | [Agent security](03-agent-security/README.md) |
| 🔌 **Using MCP tools or AI coding agents** | [MCP security](04-mcp-security/README.md) | [AI supply chain](09-ai-supply-chain/README.md) |
| 🛡️ **A security person** | [AI red teaming](11-ai-red-teaming/README.md) | [Blue team detection](12-blue-team-detection/README.md) |
| 🔬 **A student or researcher** | [Papers to read first](15-academic-papers/README.md) | [Open problems](22-research-gaps/README.md) |
| 💼 **Looking for a job** | [What employers really ask for](19-career-roadmap/README.md) | [Projects to build](21-hands-on-projects/README.md) |

### Your path

<p><a href="20-learning-curriculum/README.md"><img src="assets/learning-path.svg" alt="Learning path in five steps: basics, attacks, build, test, contribute." width="100%"></a></p>

## ⚠️ Only have two minutes? Learn this

Before you connect an AI to anything, ask three questions. This is called the **[lethal trifecta](03-agent-security/README.md#the-lethal-trifecta)**.

<p><img src="assets/lethal-trifecta.svg" alt="The lethal trifecta: an AI that sees private data, reads text from strangers, and can send data out. Remove any one and this kind of theft stops working." width="100%"></p>

## 🗺️ What is inside

<table>
<tr>
<td width="50%" valign="top">

### 📘 Understand
- [00 Foundations](00-foundations/README.md)
- [01 The landscape](01-ai-security-landscape/README.md)
- [18 Real incidents](18-security-incidents/README.md)
- [24 Glossary](24-glossary/README.md)

</td>
<td width="50%" valign="top">

### ⚔️ Attacks and defences
- [02 LLMs](02-llm-security/README.md)
- [03 Agents](03-agent-security/README.md)
- [04 MCP](04-mcp-security/README.md)
- [05 RAG](05-rag-security/README.md)
- [06 Adversarial ML](06-adversarial-ml/README.md)
- [07 Models](07-model-security/README.md)
- [08 Privacy](08-ai-privacy/README.md)
- [09 Supply chain](09-ai-supply-chain/README.md)

</td>
</tr>
<tr>
<td valign="top">

### 🛠️ Do the work
- [10 Cloud and infrastructure](10-cloud-infrastructure/README.md)
- [11 Red teaming](11-ai-red-teaming/README.md)
- [12 Detection and response](12-blue-team-detection/README.md)
- [13 Governance](13-ai-governance/README.md)
- [23 Reference architectures](23-reference-architectures/README.md)

</td>
<td valign="top">

### 🎓 Grow
- [20 Curriculum, 11 levels](20-learning-curriculum/README.md)
- [21 Ten projects](21-hands-on-projects/README.md)
- [19 Careers](19-career-roadmap/README.md)
- [22 Research gaps](22-research-gaps/README.md)
- [26 90-day and 12-month plans](26-progress-and-next-steps/README.md)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 📚 Look things up
[14 GitHub repositories (95)](14-github-repositories/README.md) · [15 Papers (104)](15-academic-papers/README.md) · [16 Universities](16-universities-and-labs/README.md) · [17 Companies](17-company-research/README.md) · [25 Bibliography](25-bibliography/README.md) · [Full index](RESEARCH_MASTER_INDEX.md)

</td>
</tr>
</table>

## 💡 Six more rules to remember

1. **Trust nothing the AI reads.** Web pages, emails, files, tool descriptions.
2. **Trust nothing the AI writes.** Never run it blindly.
3. **Put security in your code, not in the prompt.** "Please do not" is not a lock.
4. **Give the AI the least power that still does the job.**
5. **Ask a person before anything that cannot be undone.** Show the exact action.
6. **Log everything, and have a stop button you have tested.**

## 🆕 What changed recently

Older guides often miss these.

| When | What |
|---|---|
| Dec 2026 | NIST released a [draft 2.0](13-ai-governance/README.md#news-to-know-nist-is-changing-its-framework) of its AI risk framework. Comments close 8 February 2027 |
| Aug 2026 | OWASP released its [LLM Top 10 for 2026](02-llm-security/README.md#the-owasp-llm-top-10-2026-edition), in a new order |
| Jul 2026 | [MCP changed a lot](04-mcp-security/README.md#the-current-version-is-different): sessions are gone |
| Jul 2026 | Hugging Face was [breached by an autonomous AI attacker](18-security-incidents/README.md#four-cases-to-study-closely) |

## ✅ Can you trust this?

Facts were checked against original sources on **19 December 2026**: repositories were fetched, papers looked up on arXiv, flaws read from the official CVE list, and professors' details taken from their own pages.

It is still a **first version**. Paper summaries come from abstracts, the tools were not all tried, and the designs were not deployed. The [progress page](26-progress-and-next-steps/README.md) lists what was not checked.

This field moves fast. Check the date before you rely on anything.

## ⚖️ Use it responsibly

Attack only systems **you own** or have **written permission** to test. Everything here is for defence and learning. See the [rules of engagement](11-ai-red-teaming/README.md#the-method).

## 🤝 Help improve it

Found a mistake, a dead link or a confusing sentence? [Open an issue](https://github.com/vvvvvivekkk/security-for-ai/issues). "I did not understand this part" is a very welcome report.

## 📄 License

- **Text and pictures:** [CC BY 4.0](LICENSE). Share, translate, change and even sell it, as long as you give credit.
- **Code examples:** [MIT](LICENSE-CODE). Use them almost any way you like; keep the copyright notice.
- **Linked papers, tools and standards** belong to their owners and keep their own licenses.

Credit it like this:

> *Security for AI* by Aleti Vivek Reddy, https://github.com/vvvvvivekkk/security-for-ai, CC BY 4.0
