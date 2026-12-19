# Adversarial Machine Learning

> **In one sentence:** tiny, careful changes to an input can make a model confidently wrong.

## The famous example

Take a photo of a panda that a model recognises. Add a faint pattern that looks like nothing to you. The model now says "gibbon", and is *more* sure than before. This comes from [Goodfellow et al.](https://arxiv.org/abs/1412.6572).

It matters wherever a model makes a security decision: malware detection, face login, fraud checks, content filters.

## The idea in maths, slowly

Training changes the **weights** to make the loss smaller. An attack changes the **input** to make the loss bigger.

$$x_{adv} = x + \epsilon \cdot \text{sign}(\nabla_x L(\theta, x, y))$$

| Symbol | Meaning |
|---|---|
| $x$ | the original input, such as an image |
| $x_{adv}$ | the changed input |
| $\epsilon$ (epsilon) | how big a change is allowed. Small means invisible |
| $\nabla_x L$ | which way to change each pixel to increase the error |
| sign | keep only the direction: +1 or −1 |

This is **FGSM**, the simplest attack: one step. **PGD** takes many small steps and is much stronger.

## Attackers know different amounts

| Type | The attacker has | Realistic? |
|---|---|---|
| **White-box** | The whole model | Open models, insiders |
| **Black-box, scores** | Answers with probabilities | Some APIs |
| **Black-box, labels** | Only the final answer | Most products |
| **Transfer** | Their own similar model | Very realistic. Attacks often carry over |

## Defences

| Defence | Verdict |
|---|---|
| **Adversarial training**: train on attacked examples ([Madry et al.](https://arxiv.org/abs/1706.06083)) | ✅ Best known baseline. Slow, and normal accuracy drops a little |
| **Certified defences**: a mathematical promise for small changes | ✅ Real, but only for small ε and at a cost |
| **Input cleaning**, such as blurring | ❌ Usually beaten once attackers adapt |
| **Hiding gradients** | ❌ [Shown to be false safety](https://arxiv.org/abs/1802.00420) |
| **Detecting bad inputs** | 🟡 Helps as a layer |

## The lesson for all of AI security

In 2018, researchers checked the new defences at a top conference and broke most of them. In 2025, [the same thing happened](https://arxiv.org/abs/2510.09023) to prompt injection defences. Both times the defences had only been tested against attackers who did not adapt.

> Before you believe a defence, ask: **"Did someone try to break it who knew exactly how it works?"**

[On Evaluating Adversarial Robustness](https://arxiv.org/abs/1902.06705) is the checklist.

## Try it safely

Use your own model and public data such as MNIST.

1. Train a small digit classifier. Note its accuracy.
2. Attack it with FGSM from [ART](https://github.com/Trusted-AI/adversarial-robustness-toolbox) at ε = 0.1, 0.2 and 0.3.
3. Plot accuracy against ε.
4. Attack with PGD. It should be worse.
5. Do adversarial training and plot again.

**You understand it when** you can explain why the PGD line sits below the FGSM line.

## Libraries

| Library | Use it for |
|---|---|
| [ART](https://github.com/Trusted-AI/adversarial-robustness-toolbox) | Almost everything. Actively maintained |
| [AutoAttack](https://github.com/fra31/auto-attack) | A strong standard test. Old but still used |
| [RobustBench](https://github.com/RobustBench/robustbench) | Comparing robust models |
| [TextAttack](https://github.com/QData/TextAttack) | Text models |

## Go deeper

- [Adversarial Robustness: Theory and Practice](https://adversarial-ml-tutorial.org/): free tutorial with code
- [Carlini's reading list](https://nicholas.carlini.com/writing/2018/adversarial-machine-learning-reading-list.html)
- [NIST AI 100-2](https://csrc.nist.gov/pubs/ai/100/2/e2025/final): the official names for these attacks

---

<sub>⬅️ [RAG Security](../05-rag-security/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Model Security](../07-model-security/README.md) ➡️</sub>
