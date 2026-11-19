# AI Blog Writing Agent — LangGraph

This repository contains a progressive set of Jupyter notebooks exploring an AI-powered blog-writing workflow, plus a Streamlit front end.

## What is included

| File | Focus |
|---|---|
| `1_bwa_basic.ipynb` | Basic blog-writing agent implementation |
| `2_bwa_improved_prompting.ipynb` | Improved prompting approach |
| `3_bwa_research.ipynb` | Research-aware LangGraph workflow |
| `4_bwa_research_fine_tuned.ipynb` | Refined research and writing workflow |
| `tavily_test.ipynb` | Tavily search experimentation |
| `bwa_frontend.py` | Streamlit interface for the blog-writing workflow |

## Research-aware workflow

The research notebook implements a LangGraph state graph with these stages:

1. **Router** — decides whether the topic can be handled from existing knowledge or needs current web research.
2. **Research** — gathers web evidence using Tavily when required.
3. **Orchestrator / planner** — creates a structured blog plan with section goals, bullet points, target word counts and research/citation/code requirements.
4. **Parallel workers** — write individual sections using LangGraph fan-out.
5. **Reducer** — orders the sections, assembles the final Markdown article and saves it as a Markdown file.

The workflow uses Pydantic schemas for structured planning, LangGraph for orchestration, a ChatOpenAI model, and Tavily search for evidence gathering.

## Streamlit interface

The frontend provides topic input and an as-of date, a blog-generation action, tabs for plan, evidence, Markdown preview, images and logs, loading of saved Markdown blogs, and ZIP downloads for generated Markdown and available image assets.

## Technology

- Python
- LangGraph
- LangChain Core
- OpenAI Chat Models
- Tavily Search
- Pydantic
- Streamlit
- pandas

## Important repository note

The current frontend imports the compiled graph from `bwa_backend.py`, but `bwa_backend.py` is not currently present in this repository. Therefore, the frontend is not self-contained as committed. The notebooks are the available implementation walkthroughs; the frontend requires the matching backend module and dependency configuration before it can run as a standalone application.

## Suggested next steps

- Add the matching backend module or refactor the graph implementation into an importable Python package.
- Add a `requirements.txt` with pinned, tested dependencies.
- Add a safe `.env.example` for API key names (never commit real keys).
- Add a sample output and screenshots of the Streamlit UI.
- Add tests for routing, research, parallel section generation and Markdown assembly.

## Author

**Mimshad Alam** · [GitHub](https://github.com/Mimshad1999) · [LinkedIn](https://www.linkedin.com/in/mimshad-alam-995a20230/)
