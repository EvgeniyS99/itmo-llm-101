# Seminar 6 — RAG

1. Install `python -m pip install -r requirements.txt` in a virtual environment.
2. Copy `.env.example` to `.env` and configure the chat LLM endpoint.
3. Start PostgreSQL: `docker compose up -d --wait db` (optional: `docker compose up -d adminer`).
4. Open `seminar_6.ipynb` in JupyterLab from this directory.

The local embedding model is downloaded on first use. Set `USE_POSTGRES=False` to use only in-memory retrieval. The notebook recreates its demo collection `lecture_6_cat_preferences` on each ingestion. The PDF is a fictional example. Do not commit `.env`.
