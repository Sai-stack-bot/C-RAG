# Corrective RAG

This project is a practical, notebook-based implementation of a Corrective RAG (CRAG) pipeline using LangChain, FAISS, OpenAI embeddings, and LLM-based retrieval evaluation and refinement.

It demonstrates how a RAG system can:
- retrieve relevant chunks from a local PDF-based knowledge base
- evaluate whether the retrieved context is good enough
- refine or rewrite the query when needed
- optionally use web search when local retrieval is insufficient
- handle ambiguous or weak retrieval cases more reliably

## Project overview

The repository loads PDF documents from the `documents/` folder, splits them into chunks, embeds them with OpenAI, stores them in a FAISS vector index, and then evaluates whether the retrieved content is sufficient to answer user questions.

This is built as a series of experiments in Jupyter notebooks rather than a single production app, which makes it easy to study the progression from a basic RAG system to a more corrective and robust retrieval workflow.

## Repository structure

- `1_basic_rag.ipynb` — basic RAG setup with PDF ingestion, chunking, vector search, and answer generation
- `2_retrieval_refinement.ipynb` — retrieval quality improvement and chunk filtering
- `3_retrieval_evaluator.ipynb` — evaluation of retrieved documents and answer quality
- `4_web_search_refinement.ipynb` — adds web search fallback for insufficient local context
- `5_query_rewrite.ipynb` — rewrites ambiguous or under-specified questions before retrieval
- `6_ambiguous.ipynb` — handles ambiguous or weak retrieval scenarios using corrective logic
- `documents/` — source PDF books used for the knowledge base

## Core technologies

- Python
- Jupyter Notebook
- LangChain
- LangGraph
- FAISS
- OpenAI embeddings and chat models
- PyPDFLoader
- Python dotenv
- Tavily search (used in web-search refinement flow)

## Prerequisites

Before running the notebooks, make sure you have:

- Python 3.10+
- Jupyter Notebook or VS Code with notebook support
- An OpenAI API key
- A Tavily API key if you want to run the web-search refinement notebook

## Setup

1. Clone the repository
2. Open the project folder in VS Code or Jupyter
3. Create a virtual environment (recommended)
4. Install the required Python libraries:

```bash
pip install jupyter langchain langchain-community langchain-openai langchain-text-splitters langgraph python-dotenv faiss-cpu pypdf tavily-python
```

If you prefer a more minimal setup, the notebooks themselves show the exact libraries imported and can guide which ones are required for each experiment.

## Environment variables

Create a `.env` file in the project root with:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

The project uses `load_dotenv()` in the notebooks, so the environment variables are automatically loaded.

## Running the project

Open the notebooks in order:

1. `1_basic_rag.ipynb`
2. `2_retrieval_refinement.ipynb`
3. `3_retrieval_evaluator.ipynb`
4. `4_web_search_refinement.ipynb`
5. `5_query_rewrite.ipynb`
6. `6_ambiguous.ipynb`

The notebooks are designed to be run sequentially, as each one builds on the retrieval and pipeline concepts introduced earlier.

## Data source

The knowledge base is made from PDFs in the `documents/` directory:

- `book1.pdf`
- `book2.pdf`
- `book3.pdf`

These are loaded, chunked, embedded, and indexed with FAISS.

## How the workflow works

The project demonstrates an improved RAG pipeline that goes beyond simple retrieval and answer generation:

- Retrieve candidate chunks from the vector store
- Evaluate chunk relevance against the user question
- Keep only high-quality or weakly relevant context
- Refine the query when retrieval is weak or ambiguous
- Optionally fetch external web results if the local corpus is insufficient
- Generate a final answer using only relevant context

This is the core idea of Corrective RAG: detect poor retrieval early and trigger corrective actions before generating the final response.

## Notes

- This project is best suited for learning and experimentation.
- It is not a full web app or deployment-ready product by default.
- Some notebooks may require model access and API credit availability for OpenAI and Tavily.

## License

This repository does not currently include a license file. If you plan to share or reuse it publicly, consider adding an appropriate open-source license.

## Suggested next steps

- Convert the notebooks into a Python package or a single app entry point
- Add a `requirements.txt` file for reproducible installs
- Add CI checks for notebook execution or smoke tests
- Build a simple Streamlit or FastAPI front end around the pipeline
- Add logging and evaluation metrics for retrieval quality
