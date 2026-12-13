### Qasim Carim

**16 years of ECM & integration architecture → applied AI: evaluation, access-controlled RAG, document AI**

Johannesburg · [LinkedIn](https://www.linkedin.com/in/qasimcarim)

I design and build document-AI systems that fail closed, and I measure them before I trust them:
criteria written down before the results, intervals on every rate, negative results published.

- **[grounded-qa-lab](https://github.com/mqcarim/grounded-qa-lab)**: a reproducible,
  pre-registered evaluation of permission-aware RAG, from BM25 to a learned embedding and a small
  LLM reader, with CI that replays every number. Filtering only the citations still let **64 of
  400** answers disclose restricted facts; applying access inside the retrieval query leaked
  **none**.
- **[applied-document-ai-architecture](https://github.com/mqcarim/applied-document-ai-architecture)**:
  architecture, decision records and benchmarks for two document-AI systems I built. A benchmark
  found a fail-open defect on its first run after **four months** latent; a pre-registered test
  did not show a multi-agent investigator beating single-shot RAG (62/100 vs 68/100) at about
  **16×** the cost, so it did not ship.
- **[docai-patterns](https://github.com/mqcarim/applied-document-ai-architecture/tree/main/reference)**:
  five safety patterns as a small tested package (hash-chained ledger, fail-closed banding, narrow
  provider fallback, ACL-before-rank retrieval, deterministic decision gate). CI breaks the code
  on purpose and requires the tests to catch it: **17 of 17** caught.

Python · C#/.NET · PostgreSQL/pgvector · LangGraph · LLM evaluation · ECM and workflow integration
