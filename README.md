# LLM Research Agent

A **multi-agent research assistant** that takes a topic, finds real papers on arXiv, and writes an academic summary grounded in them. It then keeps answering follow-up questions and decides by itself when a question needs new research.

It runs fully on an open-weights model (**Qwen2.5-3B-Instruct** via Hugging Face Transformers), with no paid APIs.

## Architecture

```
          topic
            │
     ┌──────▼──────┐   KEYWORDS: a, b, c
     │ PlannerAgent│ ───────────────────┐
     └─────────────┘                    │
                                 ┌──────▼──────┐   arXiv API
                                 │ SearchAgent │ ─────────────► papers (title, authors, abstract, url)
                                 └──────┬──────┘
                                 ┌──────▼──────┐
                                 │ WriterAgent │ ─► academic summary that cites the papers
                                 └──────┬──────┘
                                        │
  follow-up question ──►  ┌─────────────▼─────────────┐
                          │     InteractionAgent      │ ─► answer from context
                          │ (routes the user's intent)│ ─► expand the current research
                          └───────────────────────────┘ ─► start a new research run
```

- **PlannerAgent** extracts 3–5 search keywords in a fixed `KEYWORDS:` format, with a fallback when the model ignores the format.
- **SearchAgent** queries arXiv by relevance. Grounding the answer in real papers addresses LLM hallucination.
- **WriterAgent** writes a 4–6 sentence academic paragraph from the retrieved abstracts.
- **InteractionAgent** keeps the conversation history and classifies each follow-up as *answer*, *expand* or *new research*.
- **InteractiveResearchSystem** orchestrates the pipeline, with retries and per-step error handling (empty search results, malformed model output).

## Example

```
>>> double descent phenomenon
[Planner]  KEYWORDS: double descent, overparameterization, generalization, interpolation threshold
[Search]   5 papers found on arXiv
[Writer]   The double descent phenomenon describes ...
>>> how does model size affect it?
[Router]   expand → additional search on "model-wise double descent"
```

## Running

Open `research_agent.ipynb` in Google Colab (a T4 GPU is enough) and run all cells. The first cell installs the dependencies; to run it locally, install them with `pip install -r requirements.txt`.

`docs/report.pdf` (in Serbian) covers the problem analysis, sub-problems, failure modes and evaluation.

## Author

**Vasilije Lupšić**. Built as part of the *Deep Learning* course at the School of Computing (RAF), Belgrade.
