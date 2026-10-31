# HuntRAG

**Product Hunt competitive intelligence powered by retrieval-augmented generation.** HuntRAG turns a product concept into a structured view of relevant products, user feedback, feature opportunities, and market positioning.

The project combines a local Product Hunt dataset, semantic search over product and review indexes, sentiment and feature analysis, and LLM-generated synthesis. It exposes the analysis pipeline through a FastAPI service, a Streamlit interface, and a command-line tool.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![FAISS](https://img.shields.io/badge/Retrieval-FAISS-00599C)

## Why HuntRAG

Product teams often need a fast way to understand the competitive landscape behind a new idea. HuntRAG brings product metadata and review evidence into one workflow so that a team can explore:

- Which existing products are closest to an idea
- What users praise or struggle with in competitor reviews
- Which feature requests and unmet needs recur in the available feedback
- How products position themselves and where differentiation may exist

The system is designed to support early product discovery. Its findings depend on the available dataset and should be treated as decision support, not as a substitute for primary market research.

## What it does

| Capability | How it works |
| --- | --- |
| Competitor discovery | Embeds product ideas and product descriptions, then retrieves similar products with FAISS. |
| Review retrieval | Searches indexed Product Hunt reviews related to the selected competitors and idea. |
| Sentiment analysis | Applies a configurable transformer classifier to retrieved feedback. |
| Feature and gap analysis | Extracts feature themes and prioritizes opportunities from product information and user feedback. |
| Market positioning | Summarizes competitive positioning and differentiators across the retrieved products. |
| LLM synthesis | Uses the Groq API to turn retrieved context and analysis into structured competitive intelligence. |
| Multiple ways to use it | Provides a FastAPI backend, Streamlit frontend, and CLI for indexing, analysis, statistics, and evaluation. |
| Report output | Supports JSON and Markdown reports, with optional PDF export. |

## Analysis flow

    Product idea
        ↓
    Text preprocessing and sentence embeddings
        ↓
    Product FAISS index → similar products
        ↓
    Review FAISS index → relevant feedback
        ↓
    Sentiment, feature, and positioning analysis
        ↓
    Groq LLM synthesis
        ↓
    Competitive analysis report
        ├── FastAPI
        ├── Streamlit
        └── CLI

The default embedding model is `all-MiniLM-L6-v2`; the default sentiment model is `cardiffnlp/twitter-roberta-base-sentiment-latest`. Both are configured in `config/default_config.yaml`. Model weights are downloaded by their respective libraries when first needed.

## Technology

| Layer | Technologies |
| --- | --- |
| Language and API | Python, FastAPI, Pydantic, Uvicorn |
| User interface | Streamlit |
| Retrieval | Sentence Transformers, NumPy, FAISS |
| NLP | PyTorch, Hugging Face Transformers, scikit-learn |
| Generation | Groq API; default model configured as `llama-3.3-70b-versatile` |
| Data and configuration | JSONL, YAML, local FAISS indexes |

## Getting started

### Prerequisites

- Python 3.9 or newer
- A Groq API key for LLM-generated analysis
- Enough local disk and memory for the embedding and sentiment models

### Install

Create and activate a virtual environment, then install the declared packages and the backend dependencies used by the source code:

    python -m venv .venv
    # Windows PowerShell
    .\.venv\Scripts\Activate.ps1
    # macOS or Linux
    source .venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install -r requirements.txt
    python -m pip install numpy faiss-cpu sentence-transformers torch transformers scikit-learn fastapi uvicorn python-dotenv PyYAML groq rich psutil reportlab

**Dependency note:** the current `requirements.txt` does not declare all dependencies imported by the backend, CLI, and evaluation modules. The additional install command above covers those imports. PyTorch and FAISS installation can vary by operating system and hardware; choose the appropriate PyTorch build for your environment when needed.

Set `GROQ_API_KEY` in your environment before running an analysis. The Streamlit client uses `BACKEND_URL` for the API address and defaults to `http://localhost:8000`.

### Build the local indexes

The repository includes sample product and review data under `dataset/`. Build the FAISS indexes before starting the API or running an analysis:

    python -m src.cli build-index --dataset-path dataset --index-type flat

By default, generated index files are written under `data/indices`, as configured in `config/default_config.yaml`. The generated data directory is ignored by Git and is not included in the repository.

### Start the API

    python -m src.cli serve --host 127.0.0.1 --port 8000

FastAPI's interactive documentation is available at `http://127.0.0.1:8000/docs`; ReDoc is at `http://127.0.0.1:8000/redoc`.

### Start the Streamlit app

In a second terminal, from the repository root:

    streamlit run streamlit_app/app.py --server.port 8501

Open `http://localhost:8501`. Confirm that the API is running and that `BACKEND_URL` points to it.

### Run an analysis from the CLI

After building the indexes and setting `GROQ_API_KEY`:

    python -m src.cli analyze --product-idea "An AI scheduling assistant for small teams" --max-competitors 5 --output-format markdown

The CLI also provides `build-index`, `stats`, `serve`, and `evaluate` commands. Run `python -m src.cli --help` for options.

## API overview

The API is versioned under `/api/v1` and includes:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/v1/health` | Report API and pipeline health. |
| GET | `/api/v1/dataset/stats` | Return dataset and index statistics. |
| GET | `/api/v1/metrics` | Return collected runtime metrics. |
| POST | `/api/v1/analyze` | Analyze a product idea and return a report. |
| GET | `/api/v1/analyze/{analysis_id}` | Retrieve a cached analysis result. |
| POST | `/api/v1/feature-gaps/analyze` | Analyze gaps for a product using available feedback. |
| POST | `/api/v1/feature-gaps/analyze-with-reviews` | Analyze feature gaps from caller-provided reviews. |
| POST | `/api/v1/index/rebuild` | Rebuild product and review indexes from supplied data. |

Example analysis request:

    curl -X POST http://127.0.0.1:8000/api/v1/analyze -H "Content-Type: application/json" -d "{\"product_idea\":\"An AI scheduling assistant for small teams\",\"max_competitors\":5}"

## Data and evaluation

- `dataset/products.jsonl` contains product metadata used for product retrieval.
- `dataset/reviews.jsonl` contains review text and product references used for feedback retrieval.
- `dataset/evaluation/` includes benchmark queries, sentiment-labeled reviews, and feature-gap reference data.
- `src/evaluation/` contains evaluation runners, validation logic, metrics, and report generation.

The evaluation dataset documentation identifies class imbalance in the sentiment labels. Consider that imbalance when interpreting sentiment metrics or using the labels to compare model changes.

## Repository layout

    config/                 Default model, retrieval, storage, and API settings
    dataset/                 Product, review, and evaluation JSONL/JSON data
    src/api/                 FastAPI application, request models, and routers
    src/evaluation/          Evaluation runners, metrics, and report generation
    src/modules/             Ingestion, embeddings, retrieval, analysis, and reports
    src/utils/               Configuration, logging, dataset, and index helpers
    streamlit_app/           Streamlit interface and API client
    Modelfile                Ollama model configuration for an optional local model
    ProductHunt_RAG_Finetuning.ipynb  Fine-tuning experiment notebook

## Configuration

Update `config/default_config.yaml` to change embedding and sentiment models, the Groq model, FAISS settings, retrieval limits, logging, and local storage paths. Keep API keys in environment variables rather than committing secrets.

The current runtime uses Groq for LLM generation. The included `Modelfile` references a GGUF model under `gguf_models/`, but that model file is not included; the Modelfile and fine-tuning notebook are separate experimentation artifacts and are not the active provider path used by the API and CLI.

## Current scope and limitations

- The default workflow analyzes the bundled or user-provided local dataset; it does not automatically keep a live Product Hunt corpus synchronized.
- Indexes must be built locally and are not committed.
- LLM analysis requires a working Groq API key and network access to the provider.
- Generated insights inherit the coverage and quality of the source data and the behavior of the configured models.
- The dependency manifest needs to be reconciled with backend imports to make a fresh environment reproducible with a single install command.

## License

No `LICENSE` file is included, so reuse and redistribution terms are not specified in this repository.
