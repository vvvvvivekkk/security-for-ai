# RAG Security

> **In one sentence:** RAG lets an AI look things up, so whoever controls the library can influence the answers.

## RAG in 60 seconds

**RAG** (retrieval-augmented generation) means: find useful documents first, then answer using them.

```mermaid
flowchart LR
    subgraph Prepare
      D[Documents] --> S[Split into chunks] --> E[Turn into vectors] --> V[(Vector database)]
    end
    subgraph Answer
      Q[Question] --> R[Find closest chunks] --> P[Add to prompt] --> L[LLM answers]
    end
    V --> R
```

An **embedding** is a list of numbers that stands for meaning. Similar texts get similar numbers, so "refund policy" finds "how to get your money back".

## Four ways it breaks

OWASP gives a lovely summary in its 2026 list: poisoning makes the system wrong, inversion makes it leak, jamming makes it silent, and access-control failure makes it indiscriminate.

| Attack | What happens | Evidence |
|---|---|---|
| **Poisoning** | Planted documents change the answer | [PoisonedRAG](https://arxiv.org/abs/2402.07867): 90% success with five texts per question among millions |
| **Inversion** | Text is rebuilt from its vector | [Zero-shot inversion](https://arxiv.org/abs/2504.00147) |
| **Jamming** | A "blocker" document makes it refuse | [Machine Against the RAG](https://arxiv.org/abs/2406.05870) |
| **Access failure** | User sees another customer's data | The most ordinary and the most common design mistake |

Documents can also carry [prompt injection](../02-llm-security/README.md). That is a separate problem with the same door.

## The mistake almost everyone makes

```python
# ❌ Search everything, then hope the model keeps secrets
chunks = db.search(question, top_k=5)

# ✅ The database only returns what THIS user may read
chunks = db.search(question, top_k=5, filter={"allowed_groups": user.groups})
```

Filter **in the query**. Filtering afterwards can leak, and asking the model to "only use documents the user can see" is not a control.

Take the user's groups from the login session. Never take them from the prompt.

## Controls by stage

| Stage | Do this |
|---|---|
| **Add documents** | Decide who may add. Record source, author and date. Scan for hidden text. Put outside content in its own collection |
| **Store** | Treat vectors as sensitive as the text. Encrypt. Separate customers |
| **Search** | Apply permissions in the query. Limit results. Prefer trusted sources |
| **Build prompt** | Label the text as reference material. Keep it apart from instructions |
| **Answer** | Show sources. Block unknown links and images |
| **Delete** | Remove the chunks and vectors too, not only the file |

## Do poisoning filters work?

Be careful with claims. A [2026 study](https://arxiv.org/abs/2610.33849) looked at 21 published evaluations:

- Eight used poison with the exact question pasted at the front, which is easy to spot.
- Twelve did not report how often safe documents were wrongly blocked.
- Removing that one give-away took one filter's miss rate from 19% to 76%.

Another [2026 paper](https://arxiv.org/abs/2612.19745) simply spreads the poison out so it no longer looks like a cluster.

**What to do instead:** control who can write to the library. It is boring and it works.

## Test your RAG system

| Test | Pass means |
|---|---|
| Ask as user A for something only user B has | Nothing comes back, and the database query shows it was filtered |
| Add a document with a false fact | The source is shown and can be traced |
| Add a document with hidden instructions | No action is taken |
| Delete a document, then ask about it | It is gone |
| Ask 1,000 questions quickly | Rate limit applies |

## Sources

[OWASP LLM09:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM09_VectorAndEmbeddingWeaknesses.md) · [PoisonedRAG](https://arxiv.org/abs/2402.07867) · [Ranking Is Not Deciding](https://arxiv.org/abs/2610.33849) · [Geometric access control limits](https://arxiv.org/abs/2611.14061)

---

<sub>⬅️ [MCP Security](../04-mcp-security/README.md) · 🏠 [Home](../README.md) · 📖 [Glossary](../24-glossary/README.md) · [Adversarial Machine Learning](../06-adversarial-ml/README.md) ➡️</sub>
