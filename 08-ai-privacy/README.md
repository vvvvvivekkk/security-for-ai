# AI Privacy

> **In one sentence:** models can remember, reveal and infer private facts, and "we removed the names" is not enough.

## Five ways private data gets out

| Leak | Plain meaning | Example |
|---|---|---|
| **Memorisation** | The model repeats its training data | [GPT-2 gave out names, phone numbers and emails](https://arxiv.org/abs/2012.07805) |
| **Membership inference** | Learning that *your* record was used | "This person was in the cancer study" |
| **Model inversion** | Rebuilding what a training example looked like | A rough face from a face model |
| **Context leakage** | Data in the prompt reaches the wrong person | One customer's file in another's answer |
| **Logs** | Prompts are stored and later exposed | Debug logs full of health questions |

The last two are the most ordinary. Fix them first.

## What makes a model memorise more

From [Carlini et al.](https://arxiv.org/abs/2202.07646), three things:

1. **Bigger** models
2. Text that appears **many times** in the data
3. **Longer** prompts that match the original

So removing duplicates is a cheap and real privacy control.

## Differential privacy

**The promise:** the result would look almost the same whether or not *your* record was included. So nobody can learn much about you from it.

$$P[M(D) \in S] \le e^{\epsilon} \cdot P[M(D') \in S] + \delta$$

| Symbol | Meaning |
|---|---|
| $D$ and $D'$ | two datasets that differ by one person |
| $M$ | the training process |
| $\epsilon$ | the privacy budget. **Smaller is more private** |
| $\delta$ | a tiny chance that the promise fails |

**How training does it** ([DP-SGD](https://arxiv.org/abs/1607.00133)):
1. Limit how much any one example can change the model.
2. Add random noise.
3. Keep count of the privacy spent.

**The price:** lower accuracy and slower training. Use [Opacus](https://github.com/pytorch/opacus) for PyTorch.

Always ask what ε was used and what counts as "one person". "We use differential privacy" with no numbers means very little.

## Federated learning

The data stays on each phone; only model updates are sent. Better, but not magic:

- Updates can still reveal data, so add secure aggregation and differential privacy.
- One bad participant can [plant a backdoor](https://arxiv.org/abs/1807.00459).

Practise with [Flower](https://github.com/adap/flower).

## Which tool for which problem?

| Problem | Use |
|---|---|
| Personal data in prompts | Detect and mask with [Presidio](https://github.com/microsoft/presidio) |
| Training on sensitive records | Differential privacy |
| Data cannot leave its owner | Federated learning plus the above |
| Cloud operator must not see data | [Confidential computing](../10-cloud-infrastructure/README.md) |
| User asks for deletion | Keep their data out of training, so deletion is possible |

## Before you collect anything

- [ ] Do we need this field at all?
- [ ] Who can read prompts and logs?
- [ ] How long do we keep them?
- [ ] Does our AI provider train on our data? Read the contract
- [ ] Can we delete one person's data, including vectors and backups?
- [ ] Have we removed duplicates from training data?

Privacy law differs by country. India's DPDP Act and the EU's GDPR may both apply to one product. This page is not legal advice.

## Measure it

[ML Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter) tests a model for membership leakage. Look at the true positive rate at a *very low* false positive rate. [Carlini et al.](https://arxiv.org/abs/2112.03570) explain why average accuracy hides the people who are most exposed.

## Go deeper

[The Algorithmic Foundations of Differential Privacy](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf), free textbook

---

<sub>⬅️ [Model Security](../07-model-security/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [AI Supply Chain Security](../09-ai-supply-chain/README.md) ➡️</sub>
