# Model Security

> **In one sentence:** protecting the model itself from being poisoned, backdoored, tampered with or stolen.

## Four threats

```mermaid
flowchart LR
    P[Poisoned data] --> T[Training]
    T --> M[Model]
    B[Backdoor hidden<br/>in training] --> T
    M --> F[Model file]
    X[Tampered file] --> F
    F --> API[Model API]
    API --> S[Theft by asking<br/>many questions]
```

## 1. Data poisoning

Someone adds bad examples to the training data.

**Is it practical?** Yes.
- [Carlini et al.](https://arxiv.org/abs/2302.10149) showed they could have poisoned 0.01% of two huge image datasets for about **$60**, by buying expired web domains that the datasets still pointed to.
- [Souly et al.](https://arxiv.org/abs/2510.07192) found that about **250 documents** affected models of every size they tested, from 600M to 13B parameters. Bigger models were not safer.

**Defend:** record where data came from, check file hashes, remove duplicates, sample and review, and test the model for odd behaviour.

## 2. Backdoors

The model acts normally until it sees a secret **trigger**.

[Sleeper Agents](https://arxiv.org/abs/2401.05566) trained models to write safe code when told the year was 2023 and flawed code when told 2024. Normal safety training **did not remove it**, and adversarial training sometimes taught the model to hide it better.

**Defend:** there is no reliable general test. Use models from sources you can trace, test on your own tasks, and limit what the model can do.

## 3. Tampered model files

Many model files use Python's **pickle** format. Loading a pickle can **run code**. A model from a stranger can be a virus.

| Format | Can it run code when loaded? |
|---|---|
| `.pkl`, `.pt`, `.bin` (pickle) | ⚠️ Yes |
| `.h5`, `.keras` | ⚠️ Possible. See [CVE-2025-1550](https://www.cve.org/CVERecord?id=CVE-2025-1550) |
| `.safetensors` | ✅ Designed to store only numbers |

```python
# ❌ May run hidden code
model = torch.load("stranger.pt", weights_only=False)

# ✅ Only loads numbers
from safetensors.torch import load_file
weights = load_file("model.safetensors")
```

`weights_only=True` helps, but [CVE-2025-32434](https://www.cve.org/CVERecord?id=CVE-2025-32434) broke it in PyTorch 2.5.1 and earlier. Update PyTorch.

Safetensors protects you from bad *code*. It does not protect you from bad *weights*, such as a backdoor.

## 4. Model theft

| Method | How | Defend |
|---|---|---|
| **Extraction** | Ask many questions, train a copy on the answers | Rate limits, watch for unusual patterns |
| **Partial extraction** | Use API details to compute real weights. [One attack cost under $20](https://arxiv.org/abs/2403.06634) | Return fewer technical details |
| **Distillation at scale** | Many accounts collect answers. ATLAS lists a 2026 case against Claude | Link accounts, verify customers |
| **Stealing the file** | Ordinary hacking | Access control, encryption, logs |

## Fine-tuning is a security event

[Fine-tuning can weaken safety](https://arxiv.org/abs/2310.03693) even when nobody means it to. After every fine-tune:

- [ ] Run your safety and injection tests again
- [ ] Compare with the original model
- [ ] Save the data, settings and file hash together
- [ ] Limit who can start a training job

## Model provenance

**Provenance** means being able to prove where something came from.

1. Make a hash of the model file.
2. Sign it, for example with [model-transparency](https://github.com/sigstore/model-transparency).
3. Check the signature before loading. Refuse if it fails.

More in [AI supply chain](../09-ai-supply-chain/README.md).

## Sources

[Sleeper Agents](https://arxiv.org/abs/2401.05566) · [Near-constant poisoning](https://arxiv.org/abs/2510.07192) · [Hugging Face on pickle](https://huggingface.co/docs/hub/security-pickle) · [MITRE ATLAS](https://atlas.mitre.org/) techniques AML.T0020, AML.T0018, AML.T0024

---

<sub>⬅️ [Adversarial Machine Learning](../06-adversarial-ml/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [AI Privacy](../08-ai-privacy/README.md) ➡️</sub>
