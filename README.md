# Agentic AI: Starter pack from 2025

Hands-on notebooks and small apps from learning to build with LLMs, working up from basic model calls to a tool-using shopping agent. Built mainly with [LangChain](https://python.langchain.com/), Groq, Google Gemini, Chroma and Streamlit.

## Contents

| Folder | What it covers |
| --- | --- |
| [`LLM_MANY`](LLM_MANY/) | Calling Gemini, Gemma and Groq-hosted models through LangChain; system prompts and temperature |
| [`agent_1`](agent_1/) | A product Q&A agent with custom tools, first stateless, then with conversation memory (`InMemorySaver`) |
| [`2_health`](2_health/) | Prompt chaining: extract and flag blood test values, then generate a diet plan. Includes a notebook and a Streamlit app |
| [`3_vector_search`](3_vector_search/) | Semantic search over a few news headlines with ChromaDB |
| [`4_rag_search`](4_rag_search/) | RAG over a PDF resume: load, chunk, embed, retrieve, answer |
| [`10_project_shopping_agent`](10_project_shopping_agent/) | Shopping assistant with product search, ratings, image search and checkout |

## Setup

You need Python 3.14+ and [uv](https://docs.astral.sh/uv/). From the repository root:

```bash
uv sync
```

Create a `.env` file in the root with your API keys (it is ignored by git):

```env
GOOGLE_API_KEY=your_google_key
GROQ_API_KEY=your_groq_key
```

Get keys from [Google AI Studio](https://aistudio.google.com/) and the [Groq Console](https://console.groq.com/).

## Running

**Notebooks**

```bash
uv run jupyter notebook
```

`3_vector_search` runs locally and needs no API key. It and `4_rag_search` download a small embedding model on first use. For `4_rag_search`, supply your own PDF and set `PDF_PATH` in the notebook; the original resume is not included.

**Blood work analyzer**

```bash
uv run streamlit run 2_health/streamlit_app/app.py
```

Paste in a report (a fictional sample is in `2_health/blood_work.txt`) to get a plain-language summary and an Indian diet plan. This is a learning demo, not medical advice, and the text you paste is sent to Google's API.

**Shopping assistant**

```bash
uv run python 10_project_shopping_agent/setup_db.py
uv run streamlit run 10_project_shopping_agent/app.py
```

The first command creates or refreshes the sample SQLite store. Then try "I want organic honey under $20 with a 4.5+ rating", or upload one of the images in `10_project_shopping_agent/resources`.

## How the shopping agent works

The agent (`openai/gpt-oss-120b` on Groq) chooses between four tools:

| Tool | Purpose |
| --- | --- |
| `search_products` | Search by keyword, with price and organic filters |
| `get_rating` | Get a product's average rating and review count |
| `describe_product_image` | Turn a product photo into search terms using a vision model |
| `checkout` | Save an order to the local database |

The system prompt tells it to order only after the user confirms. Checkout is simulated: no payment is taken.
