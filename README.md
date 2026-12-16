### Qasim Carim

**16 years of ECM & integration architecture → applied AI: evaluation, access-controlled RAG, knowledge graphs, document AI**

Johannesburg · [LinkedIn](https://www.linkedin.com/in/qasimcarim) · open to AI engineer and AI architect roles

I design and build document-AI systems that fail closed, and I measure them before I trust them:
criteria written down before the results, intervals on every rate, negative results published.
The two systems behind this work are real: a document and workflow platform in internal use, and a
document screening service live at small scale (25 results written back as of December 2026).

- **[grounded-qa-lab](https://github.com/mqcarim/grounded-qa-lab)**: a reproducible,
  pre-registered evaluation of permission-aware RAG on synthetic data, with CI that replays every
  number. With a small language model as the reader, filtering only the citations let **73 of 400**
  replies disclose restricted facts by exact match; applying access inside the retrieval query let
  **none** through. Five of six predictions held on the single test run (the sixth awaits human
  labels), and the model was confidently wrong on **175 of 308** answers, against 3 of 231 for an
  extractive reader. A second pre-registered study planted one attacker document per question:
  in-query access still let **0 of 31** attacked replies disclose a restricted fact, but a planted
  figure replaced **13 of 27** correct answers, and a spotlighting prompt helped against neither
  attack.
- **[applied-document-ai-architecture](https://github.com/mqcarim/applied-document-ai-architecture)**:
  architecture, decision records and benchmarks for two document-AI systems I built. Fixing OCR
  word spacing raised fully correct extractions from **29/60 to 39/60**, repeated on a second run.
  The same benchmark found a fail-open defect on its first run after **four months** latent; a pre-registered test
  did not show a multi-agent investigator beating single-shot RAG (62/100 vs 68/100) at about
  **16×** the cost, so it did not ship.
- **[docai-patterns](https://github.com/mqcarim/applied-document-ai-architecture/tree/main/reference)**:
  the reference package inside that repo: five safety patterns, tested (hash-chained ledger, fail-closed banding, narrow
  provider fallback, ACL-before-rank retrieval, deterministic decision gate). A generated
  mutation run kills **609 of 642** mutants, each of the 33 survivors is explained, and CI
  applies 22 hand-written breaks on every push.
- **[kg-grounding-lab](https://github.com/mqcarim/kg-grounding-lab)**: when does a knowledge graph
  beat vector retrieval for grounding an LLM in an institution's own records? Built so far: a graph of
  **1,404** development-finance projects from five banks' open data, with **0** SHACL violations and every
  fact in a named graph for the file it came from, and a
  [live explorer](https://mqcarim.github.io/kg-grounding-lab/) that loads all **206,740** quads into the
  browser and traces any answer row to that file's licence and SHA-256. Entity resolution was frozen with
  written targets, then measured on a fresh holdout labelled by two blind AI models: precision **1.000**,
  recall **0.729** across the whole candidate frame (95% interval 0.604 to 0.885), and is now applied in its
  own named graph. The comparison itself is pre-registered and not yet run.

Python · C#/.NET · PostgreSQL/pgvector · LangGraph · RDF, SPARQL, OWL/SHACL · LLM evaluation · ECM and workflow integration
