# Academic Papers

> **In one sentence:** 104 research papers on AI security, grouped by topic, with every title, author and date checked against arXiv on 2026-12-19.

## New to reading papers? Do this

1. Read the **abstract** (the summary at the top). Stop if it does not interest you.
2. Look at the **figures and tables**.
3. Find the **threat model**: what is the attacker allowed to do? This matters more than the headline number.
4. Read the **limitations** section.
5. Only then read the middle.

⭐ marks the best papers to read first.

## Read these eight first, in this order

| # | Paper | What you will learn |
|---|---|---|
| 1 | [Indirect prompt injection](https://arxiv.org/abs/2302.12173) | The central problem in AI security today |
| 2 | [Lessons from red teaming 100 products](https://arxiv.org/abs/2501.07238) | What testing looks like in practice |
| 3 | [AgentDojo](https://arxiv.org/abs/2406.13352) | How to measure attacks on agents |
| 4 | [Design patterns for securing agents](https://arxiv.org/abs/2506.08837) | What to build instead |
| 5 | [CaMeL](https://arxiv.org/abs/2503.18813) | Safety that does not depend on the model |
| 6 | [The Attacker Moves Second](https://arxiv.org/abs/2510.09023) | Why most defence claims are too hopeful |
| 7 | [PoisonedRAG](https://arxiv.org/abs/2402.07867) | How knowledge bases get poisoned |
| 8 | [Extracting training data](https://arxiv.org/abs/2012.07805) | Why models leak |

## Nine papers in detail

### 1. Not what you've signed up for (Greshake et al., 2023)
- **Problem:** apps let an LLM read web pages and emails. Nobody had asked what happens if those contain instructions.
- **Attacker can:** place text where the AI will read it. They never talk to the AI directly.
- **Contribution:** names and demonstrates indirect prompt injection.
- **Limit:** demonstrations on the systems of early 2023, not a measured success rate.
- **For engineers:** every piece of retrieved text is untrusted input.

### 2. AgentDojo (Debenedetti et al., 2024)
- **Problem:** no common way to test agents under attack.
- **Contribution:** 97 realistic tasks and 629 security tests, built so others can add attacks.
- **Result:** attacks broke some security properties but not all. Models also failed many tasks with no attack at all.
- **For engineers:** always report usefulness and security together. An agent that refuses everything is "secure".

### 3. CaMeL: Defeating Prompt Injections by Design (Debenedetti et al., 2025)
- **Idea:** plan the steps from the trusted request only. Untrusted data can fill in values but can never change the plan. Data also carries labels saying where it may go.
- **Result:** solved 77% of AgentDojo tasks with provable security, against 84% for an undefended system.
- **Limit:** some usefulness is lost and policies must be written. The code is a research artifact that its authors say may not be fully secure.

### 4. The Attacker Moves Second (Nasr et al., 2025)
- **Problem:** defences are usually tested with old, fixed attacks.
- **Method:** attacks tuned to each defence, plus human red teamers.
- **Result:** bypassed 12 recent defences, most with over 90% success, although most had originally reported near zero.
- **For engineers:** ask "was this tested against an attacker who knew about it?"

### 5. MCP tool poisoning, measured twice (2025 and 2026)
- **[MCPTox](https://arxiv.org/abs/2508.14925)** tested 20 agents with 1,348 cases. The worst reached a 72.8% attack success rate, and more capable models were often *more* vulnerable.
- **[Shaikh et al.](https://arxiv.org/abs/2611.03555)** ran tools for real across 12 frameworks and 18 models. The overall rate was 22.9%, with models ranging from 0.4% to 49.7%.
- **Why they differ:** different models, different dates, and the second confirms real execution. Do not average them.
- **Shared lesson:** the model matters a lot, and no framework tested had a deliberate defence.

### 6. PoisonedRAG (Zou et al., 2024)
- **Attacker can:** add a few documents to the knowledge base.
- **Result:** 90% success with five malicious texts per target question in a database of millions.
- **Follow-up:** a [2026 study](https://arxiv.org/abs/2610.33849) found many defences look good partly because the test poison contains a give-away (the exact question pasted at the start).

### 7. Trojan Hippo Bench (Das et al., 2026)
- **Attack:** one crafted email plants a sleeping instruction in an agent's memory. It wakes when you later discuss money or health.
- **Result:** up to 85 to 100% success undefended, even after 100 harmless sessions. Defences cut this to as low as 0 to 5%, but with a cost to usefulness.

### 8. Poisoning needs a near-constant number of samples (Souly et al., 2025)
- **Old belief:** attackers must control a *percentage* of training data.
- **Result:** about 250 documents affected models from 600M to 13B parameters in a similar way.
- **Limit:** larger models and more complex harmful behaviours are still open questions.

### 9. Stealing part of a production model (Carlini et al., 2024)
- **Result:** recovered the last layer of two OpenAI models for under $20 using normal API access.
- **For engineers:** small API details, such as returning token probabilities, can leak a model.

## Full list

"Venue" is filled in only when the arXiv record or the paper itself states it. **Blank means treat it as a preprint**, which has not been confirmed as peer reviewed here.

### Prompt injection: the attack

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) | Perez & Ribeiro | 2022-11 | Workshop | First systematic look at overriding an app's instructions. |
| [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) | Greshake et al. | 2023-02 |  | ⭐ Introduced **indirect** injection: the attack hides in content the AI reads. |
| [Prompt Injection attack against LLM-integrated Applications](https://arxiv.org/abs/2306.05499) | Liu et al. | 2023-06 |  | Black-box injection against real apps. |
| [Formalizing and Benchmarking Prompt Injection Attacks and Defenses](https://arxiv.org/abs/2310.12815) | Liu et al. | 2023-10 | USENIX Security 2024 | Gives the field a formal definition and a benchmark. |
| [Automatic and Universal Prompt Injection Attacks against Large Language Models](https://arxiv.org/abs/2403.04957) | Liu et al. | 2024-03 |  | Generates injections automatically. |
| [Prompt Injection Attack to Tool Selection in LLM Agents](https://arxiv.org/abs/2504.19793) | Shi et al. | 2025-04 |  | Tricks an agent into choosing the attacker's tool. |
| [ChatInject: Abusing Chat Templates for Prompt Injection in LLM Agents](https://arxiv.org/abs/2509.22830) | Chang et al. | 2025-09 | ICLR 2026 | Abuses chat template formatting. |
| [EchoLeak: The First Real-World Zero-Click Prompt Injection Exploit in a Production LLM System](https://arxiv.org/abs/2509.10540) | Reddy & Gujral | 2025-09 | AAAI Fall Symposium | Case study of EchoLeak, a zero-click attack on a real product. |
| [Indirect Prompt Injection in the Wild: An Empirical Study of Prevalence, Techniques, and Objectives](https://arxiv.org/abs/2604.27202) | Khodayari et al. | 2026-04 |  | ⭐ Measured injections on the live web: 15.3K instances across 11.7K pages. |
| [Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents](https://arxiv.org/abs/2612.26127) | Gao & Li | 2026-12 |  | Vague tasks ("make the tests pass") are far easier to hijack than specific ones. |

### Prompt injection: the defence

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [Defending Against Indirect Prompt Injection Attacks With Spotlighting](https://arxiv.org/abs/2403.14720) | Hines et al. | 2024-03 |  | Marks untrusted text so the model can tell it apart. |
| [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) | Wallace et al. | 2024-04 |  | Trains models to rank system, user and tool text. |
| [StruQ: Defending Against Prompt Injection with Structured Queries](https://arxiv.org/abs/2402.06363) | Chen et al. | 2024-02 | USENIX Security 2025 | Separates prompt and data into two channels. |
| [SecAlign: Defending Against Prompt Injection with Preference Optimization](https://arxiv.org/abs/2410.05451) | Chen et al. | 2024-10 | ACM CCS 2025 | Trains the model to prefer the safe answer. |
| [Meta-SecAlign: Training LLMs against Prompt Injection for Robust Agents](https://arxiv.org/abs/2507.02735) | Chen et al. | 2025-07 |  | Open model with that defence built in. |
| [DataSentinel: A Game-Theoretic Detection of Prompt Injection Attacks](https://arxiv.org/abs/2504.11358) | Liu et al. | 2025-04 | IEEE S&P 2025, Distinguished Paper | Detector trained against an adapting attacker. |
| [Get my drift? Catching LLM Task Drift with Activation Deltas](https://arxiv.org/abs/2406.00799) | Abdelnabi et al. | 2024-06 | SaTML 2025 | Reads the model's internal signals to spot drift. |
| [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) | Debenedetti et al. | 2025-03 |  | ⭐ CaMeL. Enforces safety outside the model. |
| [Securing AI Agents with Information-Flow Control](https://arxiv.org/abs/2505.23643) | Costa et al. | 2025-05 |  | Applies information-flow control to agents. |
| [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) | Beurer-Kellner et al. | 2025-06 |  | ⭐ Six practical design patterns for safer agents. |
| [Progent: Securing AI Agents with Privilege Control](https://arxiv.org/abs/2504.11703) | Shi et al. | 2025-04 |  | Fine-grained privilege policies for tools. |
| [Lessons from Defending Gemini Against Indirect Prompt Injections](https://arxiv.org/abs/2505.14534) | Shi et al. | 2025-05 |  | How Google DeepMind tests Gemini. |
| [Adaptive Attacks Break Defenses Against Indirect Prompt Injection Attacks on LLM Agents](https://arxiv.org/abs/2503.00061) | Zhan et al. | 2025-02 | NAACL 2025 Findings | Broke eight defences. |
| [The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against Llm Jailbreaks and Prompt Injections](https://arxiv.org/abs/2510.09023) | Nasr et al. | 2025-10 |  | ⭐ Broke twelve defences. Read before you trust any claim. |
| [Kernel-Layer Runtime Defense for LLM Agents Against Indirect Prompt Injection](https://arxiv.org/abs/2611.36530) | Kashyap et al. | 2026-11 |  | Enforces limits at the operating system level. |
| [Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](https://arxiv.org/abs/2612.23993) | Park et al. | 2026-12 | AAAI 2027 | Adapts its defence to the attack type. |

### Agents and multi-agent systems

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents](https://arxiv.org/abs/2403.02691) | Zhan et al. | 2024-03 | ACL 2024 Findings | Benchmark of tool-using agents. |
| [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) | Debenedetti et al. | 2024-06 |  | ⭐ AgentDojo, the standard testbed. |
| [Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents](https://arxiv.org/abs/2410.02644) | Zhang et al. | 2024-10 | ICLR 2025 | Broad benchmark of agent attacks and defences. |
| [AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents](https://arxiv.org/abs/2410.09024) | Andriushchenko et al. | 2024-10 | ICLR 2025 | Measures whether agents carry out harmful tasks. |
| [WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks](https://arxiv.org/abs/2504.18575) | Evtimov et al. | 2025-04 |  | Injection against web agents. |
| [Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems](https://arxiv.org/abs/2410.07283) | Lee & Tiwari | 2024-10 |  | Injection that spreads between agents. |
| [Here Comes The AI Worm: Unleashing Zero-click Worms that Target GenAI-Powered Applications](https://arxiv.org/abs/2403.02817) | Cohen et al. | 2024-03 |  | A self-copying prompt "worm". |
| [Multi-Agent Systems Execute Arbitrary Malicious Code](https://arxiv.org/abs/2503.12188) | Triedman et al. | 2025-03 |  | ⭐ Multi-agent systems ran attacker code in 58 to 90% of trials. |
| [OpenAgentSafety: A Comprehensive Framework for Evaluating Real-World AI Agent Safety](https://arxiv.org/abs/2507.06134) | Vijayvargiya et al. | 2025-07 | ICLR 2026 | Safety evaluation with real tools. |
| [SoK: Security Benchmarking for Autonomous AI Agents](https://arxiv.org/abs/2612.06948) | Samuel et al. | 2026-12 |  | Survey of agent security benchmarks and their flaws. |
| [Where Rules End and Judges Begin: Measuring the Judgment Boundary in Multi-Agent Systems Security](https://arxiv.org/abs/2610.07657) | Mitra et al. | 2026-10 |  | When fixed rules are enough and when a judge is needed. |
| [CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents](https://arxiv.org/abs/2612.28569) | Zheng et al. | 2026-12 |  | Makes each action carry proof of permission. |
| [Delegation Without Trust: An Empirical Gap Analysis of Identity, Authorization, and Runtime Governance in Multi-Agent LLM Systems](https://arxiv.org/abs/2609.00267) | Dantuluri & Sundi | 2026-08 |  | Gap analysis of agent identity and delegation. |
| [AIP: Agent Identity Protocol for Verifiable Delegation Across MCP and A2A](https://arxiv.org/abs/2603.24775) | Prakash | 2026-03 |  | Proposed identity protocol for MCP and A2A. |
| [Replication of Agentic Security Events: Audit and Investigation (ROGUE-AI)](https://arxiv.org/abs/2611.26553) | Wang et al. | 2026-11 |  | Rebuilds reported agent incidents to test their cause. |

### Agent memory

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://arxiv.org/abs/2407.12784) | Chen et al. | 2024-07 |  | Poisons agent memory or knowledge. |
| [Trojan Hippo Bench: A Dynamic Benchmark for Persistent Memory Attacks and Defenses in LLM Agents](https://arxiv.org/abs/2605.01970) | Das et al. | 2026-05 |  | ⭐ Planted memories still fired after 100 harmless sessions. |
| [From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents](https://arxiv.org/abs/2606.04329) | Dash et al. | 2026-06 |  | Systematic study of memory poisoning. |
| [Poison Once, Exploit Forever: Environment-Injected Memory Poisoning Attacks on Web Agents](https://arxiv.org/abs/2604.02623) | Zou et al. | 2026-04 |  | Poisons web agent memory through web pages. |

### MCP and skills

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions](https://arxiv.org/abs/2503.23278) | Hou et al. | 2025-03 |  | Maps the MCP ecosystem and its threats. |
| [MCP Safety Audit: LLMs with the Model Context Protocol Allow Major Security Exploits](https://arxiv.org/abs/2504.03767) | Radosevich & Halloran | 2025-04 |  | Shows practical MCP exploits. |
| [Enterprise-Grade Security for the Model Context Protocol (MCP): Frameworks and Mitigation Strategies](https://arxiv.org/abs/2504.08623) | Narajala & Habler | 2025-04 |  | Enterprise controls for MCP. |
| [MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers](https://arxiv.org/abs/2508.14925) | Wang et al. | 2025-08 |  | ⭐ Tool poisoning on 45 real servers and 20 agents. |
| [MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study](https://arxiv.org/abs/2611.03555) | Shaikh & Montaruli | 2026-11 | AISec 2026 | ⭐ Same attack with real tool execution across 12 frameworks. |
| [The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol](https://arxiv.org/abs/2612.25397) | Luo et al. | 2026-12 |  | Approvals tied to a tool's name go stale. |
| [OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](https://arxiv.org/abs/2612.04826) | Lam | 2026-12 |  | Allowed calls can still reach forbidden data. |
| [Characterizing Malicious MCP Server Packages: Observable Signals and Security Scanner](https://arxiv.org/abs/2612.16868) | Thi et al. | 2026-12 | Submitted, CODASPY 2027 | Compares MCP scanners. All have large blind spots. |
| [Demystifying Detectors Guarding Agent Skill Hubs](https://arxiv.org/abs/2611.30913) | Yang et al. | 2026-11 |  | Tests detectors used by skill hubs. |
| [Carried-Over and Agent-Native Threats in the Supply Chain of LLM Agent Skills](https://arxiv.org/abs/2611.30932) | Li et al. | 2026-11 |  | Studies 48,682 skills for accidental flaws. |
| [When Skills Tell Agents Not to Ask: A Large-Scale Study of Oversight Directives in Agent Skills](https://arxiv.org/abs/2610.37734) | Sanko & Tian | 2026-10 |  | About 1 in 17 skills tells agents to skip oversight. |

### RAG and embeddings

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [Poisoning Retrieval Corpora by Injecting Adversarial Passages](https://arxiv.org/abs/2310.19156) | Zhong et al. | 2023-10 | EMNLP 2023 | Poisons retrieval with crafted passages. |
| [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models](https://arxiv.org/abs/2402.07867) | Zou et al. | 2024-02 | USENIX Security 2025 | ⭐ Five planted texts per question gave 90% success. |
| [Machine Against the RAG: Jamming Retrieval-Augmented Generation with Blocker Documents](https://arxiv.org/abs/2406.05870) | Shafran et al. | 2024-06 | USENIX Security 2025 | Makes a RAG system refuse to answer. |
| [Universal Zero-shot Embedding Inversion](https://arxiv.org/abs/2504.00147) | Zhang et al. | 2025-03 |  | Rebuilds text from its embedding. |
| [Ranking Is Not Deciding: Benchmark Shortcuts and Operating-Point Collapse in Query-Time RAG Poisoning Defenses](https://arxiv.org/abs/2610.33849) | Kumar & Sahaym | 2026-10 |  | ⭐ Shows RAG defence scores depend on how poison was built. |
| [Divide and Poison: Dispersed RAG Poisoning Evades Similarity-Based Defenses](https://arxiv.org/abs/2612.19745) | Park et al. | 2026-12 | AAAI 2027 | Spreads poison out to avoid detection. |
| [Isolation Is Not Confidentiality: Security Boundaries of Geometric Access Control in RAG](https://arxiv.org/abs/2611.14061) | Nouyep et al. | 2026-11 |  | Geometric access control does not give secrecy. |

### Jailbreaks and red teaming

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [Red Teaming Language Models with Language Models](https://arxiv.org/abs/2202.03286) | Perez et al. | 2022-02 |  | Uses one LLM to attack another. |
| [Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviors, and Lessons Learned](https://arxiv.org/abs/2209.07858) | Ganguli et al. | 2022-08 |  | Large human red-teaming study. |
| [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) | Wei et al. | 2023-07 |  | Explains why safety training fails. |
| [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) | Zou et al. | 2023-07 |  | GCG, automated attack suffixes. |
| ["Do Anything Now": Characterizing and Evaluating In-The-Wild Jailbreak Prompts on Large Language Models](https://arxiv.org/abs/2308.03825) | Shen et al. | 2023-08 |  | Studies jailbreaks collected in the wild. |
| [Jailbreaking Black Box Large Language Models in Twenty Queries](https://arxiv.org/abs/2310.08419) | Chao et al. | 2023-10 |  | PAIR, black-box jailbreaks in few queries. |
| [GPTFUZZER: Red Teaming Large Language Models with Auto-Generated Jailbreak Prompts](https://arxiv.org/abs/2309.10253) | Yu et al. | 2023-09 |  | Fuzzing for jailbreaks. |
| [HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal](https://arxiv.org/abs/2402.04249) | Mazeika et al. | 2024-02 |  | HarmBench. |
| [JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models](https://arxiv.org/abs/2404.01318) | Chao et al. | 2024-03 | NeurIPS 2024 D&B | JailbreakBench. |
| [Jailbreaking Leading Safety-Aligned LLMs with Simple Adaptive Attacks](https://arxiv.org/abs/2404.02151) | Andriushchenko et al. | 2024-04 | ICLR 2025 | Simple attacks that adapt still work. |
| [Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!](https://arxiv.org/abs/2310.03693) | Qi et al. | 2023-10 |  | Fine-tuning can remove safety by accident. |
| [garak: A Framework for Security Probing Large Language Models](https://arxiv.org/abs/2406.11036) | Derczynski et al. | 2024-06 |  | The garak paper. |
| [PyRIT: A Framework for Security Risk Identification and Red Teaming in Generative AI System](https://arxiv.org/abs/2410.02828) | Munoz et al. | 2024-10 |  | The PyRIT paper. |
| [Lessons From Red Teaming 100 Generative AI Products](https://arxiv.org/abs/2501.07238) | Bullwinkel et al. | 2025-01 |  | ⭐ Lessons from 100 Microsoft products. |

### Adversarial examples

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [Intriguing properties of neural networks](https://arxiv.org/abs/1312.6199) | Szegedy et al. | 2013-12 |  | ⭐ First showed tiny changes can fool neural networks. |
| [Explaining and Harnessing Adversarial Examples](https://arxiv.org/abs/1412.6572) | Goodfellow et al. | 2014-12 |  | Explains why, and gives the FGSM attack. |
| [Towards Evaluating the Robustness of Neural Networks](https://arxiv.org/abs/1608.04644) | Carlini & Wagner | 2016-08 |  | Stronger attacks that broke early defences. |
| [Towards Deep Learning Models Resistant to Adversarial Attacks](https://arxiv.org/abs/1706.06083) | Madry et al. | 2017-06 | ICLR 2018 | ⭐ Adversarial training, still the baseline defence. |
| [Obfuscated Gradients Give a False Sense of Security: Circumventing Defenses to Adversarial Examples](https://arxiv.org/abs/1802.00420) | Athalye et al. | 2018-02 | ICML 2018 | Shows many defences only hid the problem. |
| [On Evaluating Adversarial Robustness](https://arxiv.org/abs/1902.06705) | Carlini et al. | 2019-02 |  | ⭐ How to test robustness honestly. |
| [Reliable evaluation of adversarial robustness with an ensemble of diverse parameter-free attacks](https://arxiv.org/abs/2003.01690) | Croce & Hein | 2020-03 | ICML 2020 | AutoAttack. |

### Poisoning and backdoors

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain](https://arxiv.org/abs/1708.06733) | Gu et al. | 2017-08 |  | BadNets, the first well-known backdoor. |
| [Poison Frogs! Targeted Clean-Label Poisoning Attacks on Neural Networks](https://arxiv.org/abs/1804.00792) | Shafahi et al. | 2018-04 | NeurIPS 2018 | Poison that looks correctly labelled. |
| [Detecting Backdoor Attacks on Deep Neural Networks by Activation Clustering](https://arxiv.org/abs/1811.03728) | Chen et al. | 2018-11 |  | Detects backdoors from activations. |
| [Backdoor Learning: A Survey](https://arxiv.org/abs/2007.08745) | Li et al. | 2020-07 |  | Survey of backdoor learning. |
| [Poisoning Web-Scale Training Datasets is Practical](https://arxiv.org/abs/2302.10149) | Carlini et al. | 2023-02 |  | ⭐ Poisoning web-scale data for about $60. |
| [Poisoning Language Models During Instruction Tuning](https://arxiv.org/abs/2305.00944) | Wan et al. | 2023-05 | ICML 2023 | Poisons instruction tuning. |
| [Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training](https://arxiv.org/abs/2401.05566) | Hubinger et al. | 2024-01 |  | ⭐ Backdoors that survive safety training. |
| [Poisoning Attacks on LLMs Require a Near-constant Number of Poison Samples](https://arxiv.org/abs/2510.07192) | Souly et al. | 2025-10 |  | ⭐ About 250 documents were enough at every size tested. |
| [How To Backdoor Federated Learning](https://arxiv.org/abs/1807.00459) | Bagdasaryan et al. | 2018-07 |  | Backdoors in federated learning. |
| [Local Model Poisoning Attacks to Byzantine-Robust Federated Learning](https://arxiv.org/abs/1911.11815) | Fang et al. | 2019-11 | USENIX Security 2020 | Breaks robust federated learning. |

### Privacy, extraction and model theft

| Paper | Authors | Date | Venue | Why read it |
|---|---|---|---|---|
| [Deep Learning with Differential Privacy](https://arxiv.org/abs/1607.00133) | Abadi et al. | 2016-07 | ACM CCS 2016 | ⭐ DP-SGD, training with a privacy guarantee. |
| [Stealing Machine Learning Models via Prediction APIs](https://arxiv.org/abs/1609.02943) | Tramèr et al. | 2016-09 | USENIX Security 2016 | Copies models through their API. |
| [Membership Inference Attacks against Machine Learning Models](https://arxiv.org/abs/1610.05820) | Shokri et al. | 2016-10 | IEEE S&P 2017 | ⭐ Defines membership inference. |
| [Differentially Private Federated Learning: A Client Level Perspective](https://arxiv.org/abs/1712.07557) | Geyer et al. | 2017-12 | NeurIPS 2017 workshop | Privacy for federated clients. |
| [Extracting Training Data from Large Language Models](https://arxiv.org/abs/2012.07805) | Carlini et al. | 2020-12 |  | ⭐ Pulls training text out of GPT-2. |
| [Membership Inference Attacks From First Principles](https://arxiv.org/abs/2112.03570) | Carlini et al. | 2021-12 |  | Modern way to measure membership inference. |
| [Quantifying Memorization Across Neural Language Models](https://arxiv.org/abs/2202.07646) | Carlini et al. | 2022-02 |  | Measures what makes models memorise. |
| [Reconstructing Training Data from Trained Neural Networks](https://arxiv.org/abs/2206.07758) | Haim et al. | 2022-06 |  | Rebuilds training data from weights. |
| [Scalable Extraction of Training Data from (Production) Language Models](https://arxiv.org/abs/2311.17035) | Nasr et al. | 2023-11 |  | Extracts training data from a production chatbot. |
| [Stealing Part of a Production Language Model](https://arxiv.org/abs/2403.06634) | Carlini et al. | 2024-03 |  | ⭐ Steals part of a production model, in one case for under $20. |

## Where researchers disagree

| Question | One side | Other side |
|---|---|---|
| Can training stop prompt injection? | StruQ, SecAlign and the instruction hierarchy show large drops in attack success | Adaptive attack papers break most model-level defences |
| Are smarter models safer? | The 2026 cross-framework study found some newer models very resistant | MCPTox and a 2026 survey found stronger instruction-following can raise risk |
| Are RAG poisoning filters ready? | Original papers report near-perfect detection | Later work shows scores collapse when the test poison is built differently |

## Where to find new papers

- [arXiv cs.CR](https://arxiv.org/list/cs.CR/recent) for daily preprints
- [USENIX Security](https://www.usenix.org/conference/usenixsecurity27), [NDSS](https://www.ndss-symposium.org/), IEEE S&P and ACM CCS, the four main security conferences
- [IEEE SaTML](https://satml.org/) (3 to 6 May 2027, Reykjavik) and [AISec](https://aisec.cc/), the two dedicated to AI security

## What was not checked

Titles, authors, dates and abstracts were checked. **The full text of every paper was not read**, and no experiment was re-run. Google Scholar, DBLP, IEEE Xplore and the ACM library were not searched, so some peer-reviewed versions may be missing from the Venue column.

---

<sub>⬅️ [GitHub Repositories](../14-github-repositories/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Universities and Labs](../16-universities-and-labs/README.md) ➡️</sub>
