# AI Engineer Portfolio

Production-style LLM apps, RAG systems and agents, each with evals, deployment and a write-up of what broke.
Built in public by a data scientist moving into AI engineering.

## Projects

| # | Project | Problem it solves | Skills it proves | Status |
|---|---------|-------------------|------------------|--------|
| 1 | **Campaign Uplift Agent** | Marketers ask in plain English which customer segment to target with a given budget; an agent runs an uplift simulator as a tool and explains the trade-offs. Built on public marketing data. | Tool use, agents, structured outputs, evals, FastAPI, Cloud Run | Planned |
| 2 | **Momentum Research Agent** | Scans a stock watchlist, computes momentum signals, backtests them and writes a reasoned research note. Research and paper trading only — no live orders. | Multi-step agents, tool design, failure handling, LLM-as-judge evals, GCP deploy | Planned |

## What "done" means for every project

A project moves to **Shipped** only when it has all of these:

- [ ] A working demo (deployed URL or short video)
- [ ] An eval set with results in the README — not just "it works"
- [ ] Deployment on GCP with a note on cost and latency
- [ ] A "what broke and how I fixed it" section
- [ ] Clean setup instructions someone else can follow

## Skill map

| Skill area | Covered by |
|------------|-----------|
| LLM app fundamentals (prompting, structured outputs, tool use) | 1, 2 |
| RAG (chunking, hybrid search, reranking, retrieval evals) | — next project |
| Agents (tool design, MCP, multi-step workflows) | 1, 2 |
| Evals and observability | 1, 2 |
| Production (FastAPI, Docker, GCP, cost/latency) | 1, 2 |
| GenAI system design | Write-ups per project |

## Stack

Python · GCP (BigQuery, Vertex AI, Cloud Run) · FastAPI · Docker

## Follow the build

I'm learning in public as **DataWithAtul** — progress, mistakes and lessons from each project.
<!-- TODO: add LinkedIn / DataWithAtul links -->
