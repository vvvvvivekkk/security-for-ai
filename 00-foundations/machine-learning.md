# Machine Learning Basics

> **In one sentence:** how a computer learns from examples, and which part of that process an attacker can touch.

## Rules versus examples

In normal programming, **you** write the rules. In **machine learning (ML)**, you show the computer many examples and it finds the rules.

To catch spam, you could write "if the email says *free money*, block it". Or you could show a model 100,000 emails marked *spam* or *not spam* and let it work out the pattern.

## The words

| Term | Plain meaning |
|---|---|
| **Model** | A function with many adjustable numbers inside |
| **Parameters / weights** | Those numbers. Large models have billions |
| **Training** | Adjusting the numbers until the answers are good |
| **Loss** | A score for how wrong the model is. Training tries to make it small |
| **Gradient** | The direction to change each number to reduce the loss |
| **Inference** | Using the finished model to get an answer |
| **Dataset** | The examples |
| **Overfitting** | Memorising the examples instead of learning the pattern |
| **Neural network** | A model made of layers of simple units |

## Training in one picture

```mermaid
flowchart LR
    D[Examples] --> M[Model guesses]
    M --> L[Compare with the right answer<br/>= loss]
    L --> G[Work out which way to change<br/>= gradient]
    G --> U[Change the weights a little]
    U --> M
```

In symbols, one step is:

$$\theta_{new} = \theta_{old} - \eta \cdot \nabla_\theta L$$

Read it as: *new weights = old weights minus a small step (η) in the direction that makes the loss (L) grow.* So the loss shrinks.

## Where attackers come in

Each stage has its own attack:

```mermaid
flowchart LR
    A[Collect data] --> B[Train] --> C[Store and share model] --> D[Use model]
    A -.- A1[Data poisoning]
    B -.- B1[Backdoors]
    C -.- C1[Tampered model files]
    D -.- D1[Adversarial examples<br/>Model theft<br/>Privacy leaks]
```

| Attack | What it does | Details |
|---|---|---|
| **Data poisoning** | Plants bad examples so the model learns wrong things | [07](../07-model-security/README.md) |
| **Backdoor** | Model acts normally until it sees a secret trigger | [07](../07-model-security/README.md) |
| **Adversarial example** | Tiny input changes cause a wrong answer | [06](../06-adversarial-ml/README.md) |
| **Model extraction** | Copies a model by asking it many questions | [07](../07-model-security/README.md) |
| **Membership inference** | Works out whether your record was in the training data | [08](../08-ai-privacy/README.md) |

Here is the neat part. Training uses gradients to change the *weights* so the loss goes **down**. An adversarial attack uses the same gradients to change the *input* so the loss goes **up**. It is the same maths, pointed the other way.

## Check yourself

- [ ] I can explain training without using the word "learn".
- [ ] I can say why overfitting is also a privacy problem. *(A model that memorises can repeat private data.)*
- [ ] I have trained a small model on handwritten digits.

## Go deeper

- [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html): builds everything from scratch on video
- [Practical Deep Learning](https://course.fast.ai/) from fast.ai: code first, theory later
- [Deep Learning](https://www.deeplearningbook.org/): the free standard textbook

---

<sub>⬅️ [Cybersecurity Basics](cybersecurity.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [LLM Fundamentals](llm-fundamentals.md) ➡️</sub>
