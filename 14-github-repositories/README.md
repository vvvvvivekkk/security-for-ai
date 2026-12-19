# GitHub Repositories

> **In one sentence:** 95 AI security repositories, each one fetched on 2026-12-19 to check that it exists, when it was last updated and which license it uses.

## How to read the tables

| Mark | Meaning | Count |
|---|---|---|
| 🟢 Active | Last commit within 90 days | 53 |
| 🟡 Slow | Last commit 3 to 12 months ago | 16 |
| 🔴 Stale | No commit for over a year | 25 |
| ⚫ Archived | The owner says it is no longer maintained | 1 |

"Stale" is not the same as "bad". Paper code is often finished on the day the paper is published. It does mean you should not build a product on it.

**Star counts are left out on purpose.** They measure popularity, not quality.

## Start with these five

1. **[garak](https://github.com/NVIDIA/garak)**: point it at a model and see what breaks.
2. **[damn-vulnerable-llm-agent](https://github.com/ReversecLabs/damn-vulnerable-llm-agent)**: attack an agent that is meant to be attacked.
3. **[AgentDojo](https://github.com/ethz-spylab/agentdojo)**: learn how injection is measured properly.
4. **[snyk/agent-scan](https://github.com/snyk/agent-scan)**: check the MCP servers and skills on your own laptop.
5. **[atlas-data](https://github.com/mitre-atlas/atlas-data)**: learn the shared language for AI attacks.

## A. Essential foundations

Read these first. They give you the vocabulary everyone else uses.

| Repository | What it does | Language | License | Last commit | Status |
|---|---|---|---|---|---|
| [GenAI-Security-Project/GenAI-LLM-Top10](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10) | OWASP's list of the ten biggest LLM app risks. This is the active home of the **2026** edition. | Markdown | CC BY-SA 4.0 | 2026-08-26 | 🟡 Slow |
| [mitre-atlas/atlas-data](https://github.com/mitre-atlas/atlas-data) | Machine-readable MITRE ATLAS: attacker tactics, techniques and real case studies for AI. | Python | MIT | 2026-11-27 | 🟢 Active |
| [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) | The MCP specification, including its security guidance. | TypeScript | MIT, moving to Apache-2.0 | 2026-12-18 | 🟢 Active |
| [OWASP/www-project-ai-testing-guide](https://github.com/OWASP/www-project-ai-testing-guide) | Step-by-step tests for AI systems. | Python | CC BY-SA 4.0 | 2026-06-01 | 🟡 Slow |
| [OWASP/www-project-machine-learning-security-top-10](https://github.com/OWASP/www-project-machine-learning-security-top-10) | Ten risks for classic (non-LLM) machine learning. | Markdown | CC BY-SA 4.0 | 2026-10-07 | 🟢 Active |
| [greshake/llm-security](https://github.com/greshake/llm-security) | Code from the paper that introduced indirect prompt injection. | Python | MIT | 2025-07-17 | 🔴 Stale |
| [ThuCCSLab/Awesome-LM-SSP](https://github.com/ThuCCSLab/Awesome-LM-SSP) | Large, regularly updated reading list on language model safety, security and privacy. | Markdown | Apache-2.0 | 2026-09-02 | 🟡 Slow |
| [corca-ai/awesome-llm-security](https://github.com/corca-ai/awesome-llm-security) | Shorter curated reading list. | Markdown | None found | 2025-08-20 | 🔴 Stale |
| [open-telemetry/semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai) | Standard names for AI logs and traces. GenAI conventions moved here from the main repo. | Markdown/YAML | Apache-2.0 | 2026-12-19 | 🟢 Active |

## B. Red teaming and evaluation tools

Tools that attack your own system so you find the holes first.

| Repository | What it does | Language | License | Last commit | Status |
|---|---|---|---|---|---|
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Command-line scanner that probes a model for many known weaknesses. Good first tool. | Python | Apache-2.0 | 2026-12-17 | 🟢 Active |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | Microsoft's framework for scripted, multi-turn attacks. The old `Azure/PyRIT` address is now only a pointer. | Python | MIT | 2026-12-19 | 🟢 Active |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | Tests and red-teams LLM apps from a config file; fits CI. Its README says it is now part of OpenAI and still MIT. | TypeScript | MIT | 2026-12-18 | 🟢 Active |
| [UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) | Evaluation framework from the UK AI Security Institute. | Python | MIT | 2026-12-18 | 🟢 Active |
| [UKGovernmentBEIS/inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals) | Ready-made evaluations for Inspect. | Python | MIT | 2026-12-14 | 🟢 Active |
| [confident-ai/deepteam](https://github.com/confident-ai/deepteam) | Red-teaming library for LLM apps, sibling of DeepEval. | Python | Apache-2.0 | 2026-12-10 | 🟢 Active |
| [confident-ai/deepeval](https://github.com/confident-ai/deepeval) | Unit-test style quality checks for LLM apps. | Python | Apache-2.0 | 2026-12-15 | 🟢 Active |
| [Giskard-AI/giskard-oss](https://github.com/Giskard-AI/giskard-oss) | Testing and scanning for agents. v3 is a rewrite; v2 is no longer maintained. | Python | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [praetorian-inc/augustus](https://github.com/praetorian-inc/augustus) | LLM vulnerability scanner written in Go. | Go | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [msoedov/agentic_security](https://github.com/msoedov/agentic_security) | Scanner and fuzzer for LLM endpoints. | Python | Apache-2.0 | 2026-12-19 | 🟢 Active |
| [cyberark/FuzzyAI](https://github.com/cyberark/FuzzyAI) | Jailbreak fuzzer. | Python | Apache-2.0 | 2026-02-06 | 🟡 Slow |
| [utkusen/promptmap](https://github.com/utkusen/promptmap) | Small prompt injection scanner that is easy to read. | Python | GPL-3.0 | 2025-12-01 | 🔴 Stale |
| [splx-ai/agentic-radar](https://github.com/splx-ai/agentic-radar) | Maps an agent workflow's tools and flags risks. | Python | Apache-2.0 | 2026-11-13 | 🟢 Active |
| [microsoft/AI-Red-Teaming-Playground-Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) | Hands-on labs with infrastructure, from Microsoft training. | C# | MIT | 2025-10-07 | 🔴 Stale |
| [GenAI-Security-Project/GenAI-Red-Team-Lab](https://github.com/GenAI-Security-Project/GenAI-Red-Team-Lab) | OWASP sandboxes for practising AI red teaming. | Python | Apache-2.0 | 2026-12-17 | 🟢 Active |
| [usnistgov/dioptra](https://github.com/usnistgov/dioptra) | NIST testbed for measuring attacks on ML models. | Python | NIST public-service terms | 2026-12-11 | 🟢 Active |
| [lakeraai/pint-benchmark](https://github.com/lakeraai/pint-benchmark) | Scores prompt injection detectors. Run by a vendor that is also ranked on it, so read results with that in mind. | Python | MIT | 2026-04-02 | 🟡 Slow |

## C. Guardrails and runtime defence

Controls that run while your system is live.

| Repository | What it does | Language | License | Last commit | Status |
|---|---|---|---|---|---|
| [NVIDIA/NeMo-Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) | Programmable rules around LLM conversations. | Python | Apache-2.0 (plus third-party notices) | 2026-12-18 | 🟢 Active |
| [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails) | Validates and repairs structured LLM output. | Python | Apache-2.0 | 2026-08-26 | 🟡 Slow |
| [openai/openai-guardrails-python](https://github.com/openai/openai-guardrails-python) | Configurable input and output checks for OpenAI apps. Marked Preview. | Python | MIT | 2026-12-15 | 🟢 Active |
| [meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) | Llama Guard, Prompt Guard, CyberSecEval and related tools. | Python | Mixed, per folder | 2026-12-08 | 🟢 Active |
| [microsoft/presidio](https://github.com/microsoft/presidio) | Finds and masks personal data in text and images. | Python | MIT | 2026-12-19 | 🟢 Active |
| [invariantlabs-ai/invariant](https://github.com/invariantlabs-ai/invariant) | Rules over sequences of tool calls, such as "read inbox, then email a stranger". | Python | Apache-2.0 | 2026-01-12 | 🟡 Slow |
| [microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) | Policy checks, agent identity and audit logs for agents. | Python | MIT | 2026-12-16 | 🟢 Active |
| [protectai/llm-guard](https://github.com/protectai/llm-guard) | Input and output scanners. **Its README says it is archived**, yet many guides still recommend it. | Python | MIT | 2026-07-09 | ⚫ Archived |
| [protectai/rebuff](https://github.com/protectai/rebuff) | Early injection detector. Historical interest only. | TypeScript | Apache-2.0 | 2024-01-25 | 🔴 Stale |
| [deadbits/vigil-llm](https://github.com/deadbits/vigil-llm) | Early injection detector. Historical interest only. | Python | Apache-2.0 | 2024-01-31 | 🔴 Stale |
| [whylabs/langkit](https://github.com/whylabs/langkit) | Text metrics for LLM monitoring. | Python | Apache-2.0 | 2024-11-22 | 🔴 Stale |

## D. MCP and agent skill security

Checks for tools, servers and skills that agents load.

| Repository | What it does | Language | License | Last commit | Status |
|---|---|---|---|---|---|
| [snyk/agent-scan](https://github.com/snyk/agent-scan) | Scans agents, MCP servers and skills on your machine. Formerly `invariantlabs-ai/mcp-scan`. | Python | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [cisco-ai-defense/mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner) | Scans MCP servers for malicious tools and code. | Python | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | Scans agent skills. | Python | Apache-2.0 | 2026-12-07 | 🟢 Active |
| [cisco-ai-defense/a2a-scanner](https://github.com/cisco-ai-defense/a2a-scanner) | Scans agent-to-agent setups. | Python | Apache-2.0 | 2026-04-16 | 🟡 Slow |
| [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) | Official debugging tool. Keep it patched: older versions had a critical flaw. | TypeScript | MIT, moving to Apache-2.0 | 2026-12-18 | 🟢 Active |
| [trailofbits/mcp-context-protector](https://github.com/trailofbits/mcp-context-protector) | Wrapper that blocks changed tool definitions until you approve them. | Python | Apache-2.0 | 2026-02-13 | 🟡 Slow |
| [slowmist/MCP-Security-Checklist](https://github.com/slowmist/MCP-Security-Checklist) | Plain checklist for MCP builders. | Markdown | MIT | 2025-04-28 | 🔴 Stale |
| [harishsg993010/damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) | Deliberately broken MCP server for practice. No license file found. | Python | None found | 2026-11-01 | 🟢 Active |
| [ReversecLabs/damn-vulnerable-llm-agent](https://github.com/ReversecLabs/damn-vulnerable-llm-agent) | Deliberately broken agent for practice. | Python | Apache-2.0 | 2025-06-25 | 🔴 Stale |

## E. Research code and benchmarks

Code behind papers. Great for learning, not for production.

| Repository | What it does | Language | License | Last commit | Status |
|---|---|---|---|---|---|
| [ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) | The standard testbed for prompt injection against agents. | Python | MIT | 2026-06-02 | 🟡 Slow |
| [google-research/camel-prompt-injection](https://github.com/google-research/camel-prompt-injection) | CaMeL, a design that separates control from data. README says it may not be fully secure. | Python | Apache-2.0 | 2025-06-20 | 🔴 Stale |
| [uiuc-kang-lab/InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent) | Benchmark of indirect injection on tool-using agents. | Python | MIT | 2024-07-02 | 🔴 Stale |
| [facebookresearch/wasp](https://github.com/facebookresearch/wasp) | Benchmark for web agents under injection. Non-commercial. | Python | CC BY-NC 4.0 | 2025-05-14 | 🔴 Stale |
| [microsoft/BIPIA](https://github.com/microsoft/BIPIA) | Indirect injection benchmark. | Python | MIT | 2024-04-15 | 🔴 Stale |
| [microsoft/llmail-inject-challenge](https://github.com/microsoft/llmail-inject-challenge) | Data and code from a public email-injection contest. | Python | MIT | 2026-09-14 | 🟡 Slow |
| [liu00222/Open-Prompt-Injection](https://github.com/liu00222/Open-Prompt-Injection) | Toolkit of injection attacks and defences. | Python | MIT | 2026-09-27 | 🟢 Active |
| [Sizhe-Chen/StruQ](https://github.com/Sizhe-Chen/StruQ) | Defence that separates prompt and data channels. Non-commercial. | Python | CC BY-NC 4.0 | 2025-11-10 | 🔴 Stale |
| [facebookresearch/SecAlign](https://github.com/facebookresearch/SecAlign) | Trains models to ignore injected text. Non-commercial. | Python | CC BY-NC 4.0 | 2025-07-23 | 🔴 Stale |
| [facebookresearch/Meta_SecAlign](https://github.com/facebookresearch/Meta_SecAlign) | Open model version of SecAlign. Non-commercial. | Python | CC BY-NC 4.0 | 2026-02-25 | 🟡 Slow |
| [sleeepeer/PoisonedRAG](https://github.com/sleeepeer/PoisonedRAG) | RAG poisoning attack code. | Python | MIT | 2026-01-27 | 🟡 Slow |
| [centerforaisafety/HarmBench](https://github.com/centerforaisafety/HarmBench) | Standard benchmark for jailbreak attacks. | Python | MIT | 2024-08-05 | 🔴 Stale |
| [JailbreakBench/jailbreakbench](https://github.com/JailbreakBench/jailbreakbench) | Open jailbreak leaderboard and data. | Python | MIT | 2025-03-31 | 🔴 Stale |
| [llm-attacks/llm-attacks](https://github.com/llm-attacks/llm-attacks) | GCG, the automated suffix attack. | Python | MIT | 2024-08-01 | 🔴 Stale |
| [patrickrchao/JailbreakingLLMs](https://github.com/patrickrchao/JailbreakingLLMs) | PAIR, where one LLM attacks another. | Python | MIT | 2024-12-01 | 🔴 Stale |
| [sherdencooper/GPTFuzz](https://github.com/sherdencooper/GPTFuzz) | Fuzzing for jailbreak prompts. | Python | MIT | 2026-02-27 | 🟡 Slow |
| [agencyenterprise/PromptInject](https://github.com/agencyenterprise/PromptInject) | Early injection framework. Historical. | Python | MIT | 2022-11-18 | 🔴 Stale |

## F. Classic ML security and privacy

For models that classify, detect or predict.

| Repository | What it does | Language | License | Last commit | Status |
|---|---|---|---|---|---|
| [Trusted-AI/adversarial-robustness-toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox) | ART. The broadest attack and defence library for ML. | Python | MIT | 2026-12-19 | 🟢 Active |
| [QData/TextAttack](https://github.com/QData/TextAttack) | Adversarial attacks on text models. | Python | MIT | 2026-08-15 | 🟡 Slow |
| [RobustBench/robustbench](https://github.com/RobustBench/robustbench) | Leaderboard of robust image models. | Python | MIT | 2025-03-31 | 🔴 Stale |
| [bethgelab/foolbox](https://github.com/bethgelab/foolbox) | Fast adversarial attacks. | Python | MIT | 2024-03-04 | 🔴 Stale |
| [fra31/auto-attack](https://github.com/fra31/auto-attack) | Strong default attack for robustness testing. | Python | MIT | 2023-01-09 | 🔴 Stale |
| [cleverhans-lab/cleverhans](https://github.com/cleverhans-lab/cleverhans) | The original attack library. Historical. | Python | MIT | 2023-01-31 | 🔴 Stale |
| [pytorch/opacus](https://github.com/pytorch/opacus) | Differential privacy training for PyTorch. | Python | Apache-2.0 | 2026-09-24 | 🟢 Active |
| [tensorflow/privacy](https://github.com/tensorflow/privacy) | Differential privacy training for TensorFlow. | Python | Apache-2.0 | 2026-12-09 | 🟢 Active |
| [google/differential-privacy](https://github.com/google/differential-privacy) | Building blocks for private statistics. | Python | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [privacytrustlab/ml_privacy_meter](https://github.com/privacytrustlab/ml_privacy_meter) | Measures how much a model leaks about its training data. | Python | MIT | 2025-04-26 | 🔴 Stale |
| [adap/flower](https://github.com/adap/flower) | Federated learning framework. | Python | Apache-2.0 | 2026-12-19 | 🟢 Active |

## G. Supply chain

Check what you download before you run it.

| Repository | What it does | Language | License | Last commit | Status |
|---|---|---|---|---|---|
| [huggingface/safetensors](https://github.com/huggingface/safetensors) | Model file format that stores weights without runnable code. | Python | Apache-2.0 | 2026-12-19 | 🟢 Active |
| [sigstore/model-transparency](https://github.com/sigstore/model-transparency) | Signs and verifies model files. | Python | Apache-2.0 | 2026-12-14 | 🟢 Active |
| [protectai/modelscan](https://github.com/protectai/modelscan) | Scans model files for unsafe code. | Python | Apache-2.0 | 2026-02-18 | 🟡 Slow |
| [trailofbits/fickling](https://github.com/trailofbits/fickling) | Inspects Python pickle files. | Python | LGPL-3.0 | 2026-12-17 | 🟢 Active |
| [CycloneDX/cyclonedx-python](https://github.com/CycloneDX/cyclonedx-python) | Creates an SBOM (ingredient list) for Python projects. | Python | Apache-2.0 | 2026-12-01 | 🟢 Active |
| [ossf/scorecard](https://github.com/ossf/scorecard) | Scores how safely an open source project is run. | Go | Apache-2.0 | 2026-12-08 | 🟢 Active |

## H. Infrastructure building blocks

Not AI tools, but secure AI systems are built from them.

| Repository | What it does | Language | License | Last commit | Status |
|---|---|---|---|---|---|
| [open-policy-agent/opa](https://github.com/open-policy-agent/opa) | General policy engine. | Go | Apache-2.0 | 2026-12-17 | 🟢 Active |
| [cedar-policy/cedar](https://github.com/cedar-policy/cedar) | Authorization language from AWS. | Rust | Apache-2.0 | 2026-12-16 | 🟢 Active |
| [openfga/openfga](https://github.com/openfga/openfga) | Relationship-based access control ("Alice can view doc 7"). | Go | Apache-2.0 | 2026-12-16 | 🟢 Active |
| [google/gvisor](https://github.com/google/gvisor) | Container sandbox with its own kernel layer. | Go | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [firecracker-microvm/firecracker](https://github.com/firecracker-microvm/firecracker) | Tiny virtual machines. | Rust | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [kata-containers/kata-containers](https://github.com/kata-containers/kata-containers) | Containers that run inside light VMs. | Rust | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [e2b-dev/E2B](https://github.com/e2b-dev/E2B) | Cloud sandboxes for AI-written code. | Python | Apache-2.0 | 2026-12-16 | 🟢 Active |
| [falcosecurity/falco](https://github.com/falcosecurity/falco) | Detects suspicious behaviour on Linux and Kubernetes. | C++ | Apache-2.0 | 2026-12-09 | 🟢 Active |
| [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) | Shared format and library for detection rules. | Python | Detection Rule License for rules | 2026-12-19 | 🟢 Active |
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | Traces and evaluates LLM apps. | TypeScript | MIT core, some folders commercial | 2026-12-18 | 🟢 Active |
| [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) | Traces and evaluates LLM apps. | TypeScript | Elastic 2.0 (not OSI open source) | 2026-12-19 | 🟢 Active |
| [traceloop/openllmetry](https://github.com/traceloop/openllmetry) | Sends LLM traces in OpenTelemetry format. | Python | Apache-2.0 | 2026-12-17 | 🟢 Active |
| [kserve/kserve](https://github.com/kserve/kserve) | Serves models on Kubernetes. | Go | Apache-2.0 | 2026-12-18 | 🟢 Active |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | Fast LLM inference server. | Python | Apache-2.0 | 2026-12-19 | 🟢 Active |
| [ray-project/ray](https://github.com/ray-project/ray) | Distributed compute for ML. Never expose it to the internet. | Python | Apache-2.0 | 2026-12-19 | 🟢 Active |

## License warnings

- **CC BY-NC 4.0** (StruQ, SecAlign, Meta SecAlign, WASP) means no commercial use. Do not put them in a client project.
- **Elastic 2.0** (Phoenix) lets you use and change the code, but not sell it as a hosted service.
- **AGPL and GPL** can require you to share your own source code. Check before you bundle them.
- **No license file** means you have no clear right to reuse the code, even though you can read it.

## Do not build a product on these

These are stale or archived. They are still fine for learning: `greshake/llm-security`, `corca-ai/awesome-llm-security`, `utkusen/promptmap`, `microsoft/AI-Red-Teaming-Playground-Labs`, `protectai/llm-guard`, `protectai/rebuff`, `deadbits/vigil-llm`, `whylabs/langkit`, `slowmist/MCP-Security-Checklist`, `ReversecLabs/damn-vulnerable-llm-agent`, `google-research/camel-prompt-injection`, `uiuc-kang-lab/InjecAgent`, `facebookresearch/wasp`, `microsoft/BIPIA`, `Sizhe-Chen/StruQ`, `facebookresearch/SecAlign`, `centerforaisafety/HarmBench`, `JailbreakBench/jailbreakbench`, `llm-attacks/llm-attacks`, `patrickrchao/JailbreakingLLMs`, `agencyenterprise/PromptInject`, `RobustBench/robustbench`, `bethgelab/foolbox`, `fra31/auto-attack`, `cleverhans-lab/cleverhans`, `privacytrustlab/ml_privacy_meter`.

## Good places to contribute

- **PyRIT** asks for help openly and labels issues "help wanted".
- **OWASP GenAI LLM Top 10** takes corrections to the 2026 release through a form in its repo.
- **inspect_evals** is a collection, so adding one well-tested evaluation is a clear first contribution.
- **Sigma** has room for AI-specific detection rules. See [blue team detection](../12-blue-team-detection/README.md).

## What was not checked

Open issues, pull request counts, stars, dependency lists and code quality were not collected. The language column is the most common source file type in the repo. Re-check the license yourself before you ship anything.

---

<sub>⬅️ [AI Governance](../13-ai-governance/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Academic Papers](../15-academic-papers/README.md) ➡️</sub>
