# Lecture 6: Retrieval-Augmented Generation (RAG)

## Materials

- [Presentation: RAG, part 1](rag_part_1.pdf)
- [Seminar notebook](seminar_6.ipynb)

## Seminar setup

1. Install `python -m pip install -r requirements.txt` in a virtual environment.
2. Open `seminar_6.ipynb` from this directory and configure `ChatOpenAI` in the notebook.
3. Optional PostgreSQL: uncomment the PostgreSQL dependencies in requirements.txt, install them, run `docker compose up -d --wait db`, and set `USE_POSTGRES=True`. Adminer is optional (`docker compose up -d adminer`).

The local embedding model is downloaded on first use. The default vector store is in memory. PostgreSQL ingestion recreates the demo collection `lecture_6_cat_preferences`. The PDF is a fictional example. Do not commit credentials.
