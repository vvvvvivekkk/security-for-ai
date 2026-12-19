# Bibliography

> **In one sentence:** the main sources behind this knowledge base, in one place. All links were opened or looked up on 2026-12-19 unless marked otherwise.

## Standards and frameworks

| Source | Publisher | Version or date |
|---|---|---|
| [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | OWASP | 2026 edition, August 2026 |
| [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | OWASP | 9 December 2025 |
| [OWASP MCP Top 10](https://owasp.org/projects/mcp-top-10) | OWASP | Beta |
| [OWASP AISVS](https://github.com/OWASP/AISVS) | OWASP | 1.0, as cited by the LLM Top 10 |
| [MITRE ATLAS](https://atlas.mitre.org/) | MITRE | Data file 5.6.0, release tag v2026.11 |
| [AI 100-2 E2025: Adversarial ML taxonomy](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | NIST | March 2025 |
| [AI Risk Management Framework page](https://www.nist.gov/itl/ai-risk-management-framework) | NIST | 1.0 final (2023); 2.0 draft, 9 December 2026 |
| [AI 600-1: Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) | NIST | July 2024 |
| [SP 800-218A: Secure development for GenAI](https://csrc.nist.gov/pubs/sp/800/218/a/final) | NIST | July 2024 |
| [Secure AI Framework (SAIF)](https://saif.google/) | Google | Living document |
| [AI Controls Matrix](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix) | CSA | Living document |
| [Guidelines for secure AI system development](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) | UK NCSC | November 2023 |
| [ISO/IEC 42001](https://www.iso.org/standard/42001) | ISO | 2023. Paid; page blocked automated access |
| [EU AI Act timeline](https://artificialintelligenceact.eu/implementation-timeline/) | Future of Life Institute (unofficial) | Updated 31 August 2026 |
| [SLSA](https://slsa.dev/) | OpenSSF | Living document |
| [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28) | MCP project | 2026-07-28 |
| [MCP security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) | MCP project | 2026-07-28 |

## Company and practitioner sources

| Source | Date |
|---|---|
| [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/), Meta | 31 October 2025 |
| [The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), Simon Willison | 16 June 2025 |
| [Sandboxing agentic workflows](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/), NVIDIA | 30 January 2026 |
| [Layered defence against prompt injection](https://blog.google/security/mitigating-prompt-injection-attacks/), Google | 13 June 2025 |
| [Mitigating prompt injections in browser use](https://www.anthropic.com/research/prompt-injection-defenses), Anthropic | Undated on page |
| [Claude Code sandboxing](https://www.anthropic.com/research/claude-code-sandboxing), Anthropic | Undated on page |
| [Understanding prompt injections](https://openai.com/index/prompt-injections/), OpenAI | 7 November 2025 |
| [Security incident disclosure](https://huggingface.co/blog/security-incident-july-2026), Hugging Face | 16 July 2026 |
| [Pickle scanning](https://huggingface.co/docs/hub/security-pickle), Hugging Face | Living document |
| [AI Security Scoping Matrix](https://aws.amazon.com/ai/security/generative-ai-scoping-matrix/), AWS | Living document |
| [AI red team documentation](https://learn.microsoft.com/en-us/security/ai-red-team/), Microsoft | Living document |
| [Databricks AI Security Framework](https://www.databricks.com/resources/whitepaper/databricks-ai-security-framework-dasf) | Living document |
| [Cost of a Data Breach 2026](https://www.ibm.com/reports/data-breach), IBM | 2026. Vendor research |
| [Tool poisoning notification](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks), Invariant Labs | April 2025 |
| [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/), Apple | June 2024 |

## Vulnerability records

All read from the official [CVE list](https://github.com/CVEProject/cvelistV5). See [security incidents](../18-security-incidents/README.md) for details.

## Papers (104)


**Prompt injection: the attack**

- Perez & Ribeiro (2022). *Ignore Previous Prompt: Attack Techniques For Language Models*. arXiv:[2211.09527](https://arxiv.org/abs/2211.09527). Workshop.
- Greshake et al. (2023). *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*. arXiv:[2302.12173](https://arxiv.org/abs/2302.12173).
- Liu et al. (2023). *Prompt Injection attack against LLM-integrated Applications*. arXiv:[2306.05499](https://arxiv.org/abs/2306.05499).
- Liu et al. (2023). *Formalizing and Benchmarking Prompt Injection Attacks and Defenses*. arXiv:[2310.12815](https://arxiv.org/abs/2310.12815). USENIX Security 2024.
- Liu et al. (2024). *Automatic and Universal Prompt Injection Attacks against Large Language Models*. arXiv:[2403.04957](https://arxiv.org/abs/2403.04957).
- Shi et al. (2025). *Prompt Injection Attack to Tool Selection in LLM Agents*. arXiv:[2504.19793](https://arxiv.org/abs/2504.19793).
- Chang et al. (2025). *ChatInject: Abusing Chat Templates for Prompt Injection in LLM Agents*. arXiv:[2509.22830](https://arxiv.org/abs/2509.22830). ICLR 2026.
- Reddy & Gujral (2025). *EchoLeak: The First Real-World Zero-Click Prompt Injection Exploit in a Production LLM System*. arXiv:[2509.10540](https://arxiv.org/abs/2509.10540). AAAI Fall Symposium.
- Khodayari et al. (2026). *Indirect Prompt Injection in the Wild: An Empirical Study of Prevalence, Techniques, and Objectives*. arXiv:[2604.27202](https://arxiv.org/abs/2604.27202).
- Gao & Li (2026). *Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents*. arXiv:[2612.26127](https://arxiv.org/abs/2612.26127).

**Prompt injection: the defence**

- Hines et al. (2024). *Defending Against Indirect Prompt Injection Attacks With Spotlighting*. arXiv:[2403.14720](https://arxiv.org/abs/2403.14720).
- Wallace et al. (2024). *The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions*. arXiv:[2404.13208](https://arxiv.org/abs/2404.13208).
- Chen et al. (2024). *StruQ: Defending Against Prompt Injection with Structured Queries*. arXiv:[2402.06363](https://arxiv.org/abs/2402.06363). USENIX Security 2025.
- Chen et al. (2024). *SecAlign: Defending Against Prompt Injection with Preference Optimization*. arXiv:[2410.05451](https://arxiv.org/abs/2410.05451). ACM CCS 2025.
- Chen et al. (2025). *Meta-SecAlign: Training LLMs against Prompt Injection for Robust Agents*. arXiv:[2507.02735](https://arxiv.org/abs/2507.02735).
- Liu et al. (2025). *DataSentinel: A Game-Theoretic Detection of Prompt Injection Attacks*. arXiv:[2504.11358](https://arxiv.org/abs/2504.11358). IEEE S&P 2025, Distinguished Paper.
- Abdelnabi et al. (2024). *Get my drift? Catching LLM Task Drift with Activation Deltas*. arXiv:[2406.00799](https://arxiv.org/abs/2406.00799). SaTML 2025.
- Debenedetti et al. (2025). *Defeating Prompt Injections by Design*. arXiv:[2503.18813](https://arxiv.org/abs/2503.18813).
- Costa et al. (2025). *Securing AI Agents with Information-Flow Control*. arXiv:[2505.23643](https://arxiv.org/abs/2505.23643).
- Beurer-Kellner et al. (2025). *Design Patterns for Securing LLM Agents against Prompt Injections*. arXiv:[2506.08837](https://arxiv.org/abs/2506.08837).
- Shi et al. (2025). *Progent: Securing AI Agents with Privilege Control*. arXiv:[2504.11703](https://arxiv.org/abs/2504.11703).
- Shi et al. (2025). *Lessons from Defending Gemini Against Indirect Prompt Injections*. arXiv:[2505.14534](https://arxiv.org/abs/2505.14534).
- Zhan et al. (2025). *Adaptive Attacks Break Defenses Against Indirect Prompt Injection Attacks on LLM Agents*. arXiv:[2503.00061](https://arxiv.org/abs/2503.00061). NAACL 2025 Findings.
- Nasr et al. (2025). *The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against Llm Jailbreaks and Prompt Injections*. arXiv:[2510.09023](https://arxiv.org/abs/2510.09023).
- Kashyap et al. (2026). *Kernel-Layer Runtime Defense for LLM Agents Against Indirect Prompt Injection*. arXiv:[2611.36530](https://arxiv.org/abs/2611.36530).
- Park et al. (2026). *Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy*. arXiv:[2612.23993](https://arxiv.org/abs/2612.23993). AAAI 2027.

**Agents and multi-agent systems**

- Zhan et al. (2024). *InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents*. arXiv:[2403.02691](https://arxiv.org/abs/2403.02691). ACL 2024 Findings.
- Debenedetti et al. (2024). *AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents*. arXiv:[2406.13352](https://arxiv.org/abs/2406.13352).
- Zhang et al. (2024). *Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents*. arXiv:[2410.02644](https://arxiv.org/abs/2410.02644). ICLR 2025.
- Andriushchenko et al. (2024). *AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents*. arXiv:[2410.09024](https://arxiv.org/abs/2410.09024). ICLR 2025.
- Evtimov et al. (2025). *WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks*. arXiv:[2504.18575](https://arxiv.org/abs/2504.18575).
- Lee & Tiwari (2024). *Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems*. arXiv:[2410.07283](https://arxiv.org/abs/2410.07283).
- Cohen et al. (2024). *Here Comes The AI Worm: Unleashing Zero-click Worms that Target GenAI-Powered Applications*. arXiv:[2403.02817](https://arxiv.org/abs/2403.02817).
- Triedman et al. (2025). *Multi-Agent Systems Execute Arbitrary Malicious Code*. arXiv:[2503.12188](https://arxiv.org/abs/2503.12188).
- Vijayvargiya et al. (2025). *OpenAgentSafety: A Comprehensive Framework for Evaluating Real-World AI Agent Safety*. arXiv:[2507.06134](https://arxiv.org/abs/2507.06134). ICLR 2026.
- Samuel et al. (2026). *SoK: Security Benchmarking for Autonomous AI Agents*. arXiv:[2612.06948](https://arxiv.org/abs/2612.06948).
- Mitra et al. (2026). *Where Rules End and Judges Begin: Measuring the Judgment Boundary in Multi-Agent Systems Security*. arXiv:[2610.07657](https://arxiv.org/abs/2610.07657).
- Zheng et al. (2026). *CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents*. arXiv:[2612.28569](https://arxiv.org/abs/2612.28569).
- Dantuluri & Sundi (2026). *Delegation Without Trust: An Empirical Gap Analysis of Identity, Authorization, and Runtime Governance in Multi-Agent LLM Systems*. arXiv:[2609.00267](https://arxiv.org/abs/2609.00267).
- Prakash (2026). *AIP: Agent Identity Protocol for Verifiable Delegation Across MCP and A2A*. arXiv:[2603.24775](https://arxiv.org/abs/2603.24775).
- Wang et al. (2026). *Replication of Agentic Security Events: Audit and Investigation (ROGUE-AI)*. arXiv:[2611.26553](https://arxiv.org/abs/2611.26553).

**Agent memory**

- Chen et al. (2024). *AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases*. arXiv:[2407.12784](https://arxiv.org/abs/2407.12784).
- Das et al. (2026). *Trojan Hippo Bench: A Dynamic Benchmark for Persistent Memory Attacks and Defenses in LLM Agents*. arXiv:[2605.01970](https://arxiv.org/abs/2605.01970).
- Dash et al. (2026). *From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents*. arXiv:[2606.04329](https://arxiv.org/abs/2606.04329).
- Zou et al. (2026). *Poison Once, Exploit Forever: Environment-Injected Memory Poisoning Attacks on Web Agents*. arXiv:[2604.02623](https://arxiv.org/abs/2604.02623).

**MCP and skills**

- Hou et al. (2025). *Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions*. arXiv:[2503.23278](https://arxiv.org/abs/2503.23278).
- Radosevich & Halloran (2025). *MCP Safety Audit: LLMs with the Model Context Protocol Allow Major Security Exploits*. arXiv:[2504.03767](https://arxiv.org/abs/2504.03767).
- Narajala & Habler (2025). *Enterprise-Grade Security for the Model Context Protocol (MCP): Frameworks and Mitigation Strategies*. arXiv:[2504.08623](https://arxiv.org/abs/2504.08623).
- Wang et al. (2025). *MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers*. arXiv:[2508.14925](https://arxiv.org/abs/2508.14925).
- Shaikh & Montaruli (2026). *MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study*. arXiv:[2611.03555](https://arxiv.org/abs/2611.03555). AISec 2026.
- Luo et al. (2026). *The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol*. arXiv:[2612.25397](https://arxiv.org/abs/2612.25397).
- Lam (2026). *OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant*. arXiv:[2612.04826](https://arxiv.org/abs/2612.04826).
- Thi et al. (2026). *Characterizing Malicious MCP Server Packages: Observable Signals and Security Scanner*. arXiv:[2612.16868](https://arxiv.org/abs/2612.16868). Submitted, CODASPY 2027.
- Yang et al. (2026). *Demystifying Detectors Guarding Agent Skill Hubs*. arXiv:[2611.30913](https://arxiv.org/abs/2611.30913).
- Li et al. (2026). *Carried-Over and Agent-Native Threats in the Supply Chain of LLM Agent Skills*. arXiv:[2611.30932](https://arxiv.org/abs/2611.30932).
- Sanko & Tian (2026). *When Skills Tell Agents Not to Ask: A Large-Scale Study of Oversight Directives in Agent Skills*. arXiv:[2610.37734](https://arxiv.org/abs/2610.37734).

**RAG and embeddings**

- Zhong et al. (2023). *Poisoning Retrieval Corpora by Injecting Adversarial Passages*. arXiv:[2310.19156](https://arxiv.org/abs/2310.19156). EMNLP 2023.
- Zou et al. (2024). *PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models*. arXiv:[2402.07867](https://arxiv.org/abs/2402.07867). USENIX Security 2025.
- Shafran et al. (2024). *Machine Against the RAG: Jamming Retrieval-Augmented Generation with Blocker Documents*. arXiv:[2406.05870](https://arxiv.org/abs/2406.05870). USENIX Security 2025.
- Zhang et al. (2025). *Universal Zero-shot Embedding Inversion*. arXiv:[2504.00147](https://arxiv.org/abs/2504.00147).
- Kumar & Sahaym (2026). *Ranking Is Not Deciding: Benchmark Shortcuts and Operating-Point Collapse in Query-Time RAG Poisoning Defenses*. arXiv:[2610.33849](https://arxiv.org/abs/2610.33849).
- Park et al. (2026). *Divide and Poison: Dispersed RAG Poisoning Evades Similarity-Based Defenses*. arXiv:[2612.19745](https://arxiv.org/abs/2612.19745). AAAI 2027.
- Nouyep et al. (2026). *Isolation Is Not Confidentiality: Security Boundaries of Geometric Access Control in RAG*. arXiv:[2611.14061](https://arxiv.org/abs/2611.14061).

**Jailbreaks and red teaming**

- Perez et al. (2022). *Red Teaming Language Models with Language Models*. arXiv:[2202.03286](https://arxiv.org/abs/2202.03286).
- Ganguli et al. (2022). *Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviors, and Lessons Learned*. arXiv:[2209.07858](https://arxiv.org/abs/2209.07858).
- Wei et al. (2023). *Jailbroken: How Does LLM Safety Training Fail?*. arXiv:[2307.02483](https://arxiv.org/abs/2307.02483).
- Zou et al. (2023). *Universal and Transferable Adversarial Attacks on Aligned Language Models*. arXiv:[2307.15043](https://arxiv.org/abs/2307.15043).
- Shen et al. (2023). *"Do Anything Now": Characterizing and Evaluating In-The-Wild Jailbreak Prompts on Large Language Models*. arXiv:[2308.03825](https://arxiv.org/abs/2308.03825).
- Chao et al. (2023). *Jailbreaking Black Box Large Language Models in Twenty Queries*. arXiv:[2310.08419](https://arxiv.org/abs/2310.08419).
- Yu et al. (2023). *GPTFUZZER: Red Teaming Large Language Models with Auto-Generated Jailbreak Prompts*. arXiv:[2309.10253](https://arxiv.org/abs/2309.10253).
- Mazeika et al. (2024). *HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal*. arXiv:[2402.04249](https://arxiv.org/abs/2402.04249).
- Chao et al. (2024). *JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models*. arXiv:[2404.01318](https://arxiv.org/abs/2404.01318). NeurIPS 2024 D&B.
- Andriushchenko et al. (2024). *Jailbreaking Leading Safety-Aligned LLMs with Simple Adaptive Attacks*. arXiv:[2404.02151](https://arxiv.org/abs/2404.02151). ICLR 2025.
- Qi et al. (2023). *Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!*. arXiv:[2310.03693](https://arxiv.org/abs/2310.03693).
- Derczynski et al. (2024). *garak: A Framework for Security Probing Large Language Models*. arXiv:[2406.11036](https://arxiv.org/abs/2406.11036).
- Munoz et al. (2024). *PyRIT: A Framework for Security Risk Identification and Red Teaming in Generative AI System*. arXiv:[2410.02828](https://arxiv.org/abs/2410.02828).
- Bullwinkel et al. (2025). *Lessons From Red Teaming 100 Generative AI Products*. arXiv:[2501.07238](https://arxiv.org/abs/2501.07238).

**Adversarial examples**

- Szegedy et al. (2013). *Intriguing properties of neural networks*. arXiv:[1312.6199](https://arxiv.org/abs/1312.6199).
- Goodfellow et al. (2014). *Explaining and Harnessing Adversarial Examples*. arXiv:[1412.6572](https://arxiv.org/abs/1412.6572).
- Carlini & Wagner (2016). *Towards Evaluating the Robustness of Neural Networks*. arXiv:[1608.04644](https://arxiv.org/abs/1608.04644).
- Madry et al. (2017). *Towards Deep Learning Models Resistant to Adversarial Attacks*. arXiv:[1706.06083](https://arxiv.org/abs/1706.06083). ICLR 2018.
- Athalye et al. (2018). *Obfuscated Gradients Give a False Sense of Security: Circumventing Defenses to Adversarial Examples*. arXiv:[1802.00420](https://arxiv.org/abs/1802.00420). ICML 2018.
- Carlini et al. (2019). *On Evaluating Adversarial Robustness*. arXiv:[1902.06705](https://arxiv.org/abs/1902.06705).
- Croce & Hein (2020). *Reliable evaluation of adversarial robustness with an ensemble of diverse parameter-free attacks*. arXiv:[2003.01690](https://arxiv.org/abs/2003.01690). ICML 2020.

**Poisoning and backdoors**

- Gu et al. (2017). *BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain*. arXiv:[1708.06733](https://arxiv.org/abs/1708.06733).
- Shafahi et al. (2018). *Poison Frogs! Targeted Clean-Label Poisoning Attacks on Neural Networks*. arXiv:[1804.00792](https://arxiv.org/abs/1804.00792). NeurIPS 2018.
- Chen et al. (2018). *Detecting Backdoor Attacks on Deep Neural Networks by Activation Clustering*. arXiv:[1811.03728](https://arxiv.org/abs/1811.03728).
- Li et al. (2020). *Backdoor Learning: A Survey*. arXiv:[2007.08745](https://arxiv.org/abs/2007.08745).
- Carlini et al. (2023). *Poisoning Web-Scale Training Datasets is Practical*. arXiv:[2302.10149](https://arxiv.org/abs/2302.10149).
- Wan et al. (2023). *Poisoning Language Models During Instruction Tuning*. arXiv:[2305.00944](https://arxiv.org/abs/2305.00944). ICML 2023.
- Hubinger et al. (2024). *Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training*. arXiv:[2401.05566](https://arxiv.org/abs/2401.05566).
- Souly et al. (2025). *Poisoning Attacks on LLMs Require a Near-constant Number of Poison Samples*. arXiv:[2510.07192](https://arxiv.org/abs/2510.07192).
- Bagdasaryan et al. (2018). *How To Backdoor Federated Learning*. arXiv:[1807.00459](https://arxiv.org/abs/1807.00459).
- Fang et al. (2019). *Local Model Poisoning Attacks to Byzantine-Robust Federated Learning*. arXiv:[1911.11815](https://arxiv.org/abs/1911.11815). USENIX Security 2020.

**Privacy, extraction and model theft**

- Abadi et al. (2016). *Deep Learning with Differential Privacy*. arXiv:[1607.00133](https://arxiv.org/abs/1607.00133). ACM CCS 2016.
- Tramèr et al. (2016). *Stealing Machine Learning Models via Prediction APIs*. arXiv:[1609.02943](https://arxiv.org/abs/1609.02943). USENIX Security 2016.
- Shokri et al. (2016). *Membership Inference Attacks against Machine Learning Models*. arXiv:[1610.05820](https://arxiv.org/abs/1610.05820). IEEE S&P 2017.
- Geyer et al. (2017). *Differentially Private Federated Learning: A Client Level Perspective*. arXiv:[1712.07557](https://arxiv.org/abs/1712.07557). NeurIPS 2017 workshop.
- Carlini et al. (2020). *Extracting Training Data from Large Language Models*. arXiv:[2012.07805](https://arxiv.org/abs/2012.07805).
- Carlini et al. (2021). *Membership Inference Attacks From First Principles*. arXiv:[2112.03570](https://arxiv.org/abs/2112.03570).
- Carlini et al. (2022). *Quantifying Memorization Across Neural Language Models*. arXiv:[2202.07646](https://arxiv.org/abs/2202.07646).
- Haim et al. (2022). *Reconstructing Training Data from Trained Neural Networks*. arXiv:[2206.07758](https://arxiv.org/abs/2206.07758).
- Nasr et al. (2023). *Scalable Extraction of Training Data from (Production) Language Models*. arXiv:[2311.17035](https://arxiv.org/abs/2311.17035).
- Carlini et al. (2024). *Stealing Part of a Production Language Model*. arXiv:[2403.06634](https://arxiv.org/abs/2403.06634).

## Job postings

Read from public job boards on 2026-12-19. See the [career roadmap](../19-career-roadmap/README.md) for the list. Job links expire quickly.

---

<sub>⬅️ [Glossary](../24-glossary/README.md) · 🏠 [Home](../README.md) · [Progress and Next Steps](../26-progress-and-next-steps/README.md) ➡️</sub>
