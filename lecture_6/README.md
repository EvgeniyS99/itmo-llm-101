# Lecture 6: RAG and LLM System Evaluation

This lecture covers the architecture of retrieval-augmented generation (RAG) systems, including document ingestion, chunking, embeddings, vector stores, dense and sparse retrieval, hybrid search, and response generation. It also covers advanced RAG techniques and the evaluation of LLM systems: component-level and end-to-end evaluation, offline and online evaluation, retrieval and generation metrics, deterministic evaluation, LLM-as-a-judge, and benchmark-based experimentation.

## Learning Outcomes

After this lecture, participants will be able to:

- design a RAG pipeline from document ingestion and indexing to retrieval and generation;
- compare dense, sparse, and hybrid retrieval, embedding models, vector stores, and approximate nearest-neighbor indexes;
- explain advanced RAG techniques such as query transformation, reranking, and chunk deduplication;
- evaluate retrieval quality, generation quality, and end-to-end task performance;
- design offline benchmarks and online evaluation workflows using deterministic checks, LLM-as-a-judge, and user feedback.

## Materials

- [Presentation: RAG, Part 1](rag_part_1.pdf) — RAG fundamentals.
- [Presentation: RAG, Part 2](rag_part_2.pdf) — LLM system evaluation, advanced RAG, and agentic search.
- [Seminar notebook](seminar_6.ipynb)
- [Final project: Financial Research Agent](FINAL_PROJECT.md)

## Seminar setup

1. Install `python -m pip install -r requirements.txt` in a virtual environment.
2. Open `seminar_6.ipynb` from this directory and configure `ChatOpenAI` in the notebook.
3. Optional PostgreSQL: uncomment the PostgreSQL dependencies in requirements.txt, install them, run `docker compose up -d --wait db`, and set `USE_POSTGRES=True`. Adminer is optional (`docker compose up -d adminer`).

The local embedding model is downloaded on first use. The default vector store is in memory. PostgreSQL ingestion recreates the demo collection `lecture_6_cat_preferences`. The PDF is a fictional example. Do not commit credentials.
