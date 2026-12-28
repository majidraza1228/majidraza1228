<p align="center">
  <img src="assets/banner.svg" alt="AI Engineer and Agent Builder — LLM applications, agent workflows, and evaluation tools" width="100%" />
</p>

I’m **Syed M Raza**, a software architect building LLM-powered applications, automations, and agent workflows.

My current work spans enterprise search, observable agent workflows, software delivery automation, and specialist AI skills.

### What I’m building

**[Enterprise Search](https://github.com/majidraza1228/enterpise-search)** — Find answers in company documents, with citations back to the source. The project combines hybrid retrieval, reranking, and citation checks in a FastAPI and LangGraph pipeline.  
[Explore the architecture and setup](https://github.com/majidraza1228/enterpise-search#architecture)

**[Software Factory](https://github.com/majidraza1228/software-factory)** — Move a written specification through planning, test writing, implementation, and review to a pull request. The workflow uses isolated agents, worktrees, and automated quality gates, with human PR review.  
[Follow one ticket through the workflow](https://github.com/majidraza1228/software-factory/blob/main/docs/WALKTHROUGH.md)

**[Multi-step Autonomous Agent](https://github.com/majidraza1228/Multi-step-autonomous-agent)** — A LangGraph workflow demonstrating multi-step tool use, policy checks, human approval, and agent observability. The current reasoner is scripted.  
**Observability:** When enabled, OpenTelemetry batches one `agent.run` summary span to Arize AX at the end of each completed, escalated, or aborted run. Attributes include `run_id`, `domain`, `step_count`, and `outcome`; the run ID connects the trace to individual steps in the API. Per-step spans, token/cost tracking, and end-to-end run timing are not yet exported.  
[See the Arize dashboard and tracing guide](https://github.com/majidraza1228/Multi-step-autonomous-agent#viewing-agent-traces-in-arize-ax) · [Read the tracing implementation](https://github.com/majidraza1228/Multi-step-autonomous-agent/blob/main/agent/tracing.py)

**[AI Product Team / AI Engineer Squad](https://github.com/majidraza1228/ai-product-team)** — A personal team of reusable Claude Code skills: a coordinator, Claude, OpenAI, and Copilot specialists, and a research agent. It supports cross-platform AI engineering research and learning.  
[Meet the specialists and try the skills](https://github.com/majidraza1228/ai-product-team#the-team)

**[AI Agent Patterns](https://github.com/majidraza1228/ai-agent-patterns)** — Eight agent architecture examples, from prompt chaining to multi-agent coordination, with a routing evaluation that logs results to JSONL and enforces a pass-rate threshold.

**[LLM Eval](https://github.com/majidraza1228/llm-eval)** — Python evaluation library with structured judge verdicts, exact-match/BLEU/ROUGE-L scorers, token tracking, run IDs, and a CLI for threshold-based checks.

These are evolving projects; each repository documents its scope and how to get started.

### Supporting tools

| Project | Focus |
| --- | --- |
| [Agent Loop Eval](https://github.com/majidraza1228/agent-loop-eval) | Python patterns for agent loops, visualization, and performance tracking. |
| [Evaluation Framework](https://github.com/majidraza1228/syed-eval-framework) | Evaluation design skills covering error discovery, judge calibration, RAG, tool use, and observability guidance, paired with the LLM Eval execution library. |
| [Agentic Dev Template](https://github.com/majidraza1228/agentic-dev-template) | A customizable starting point for development with Claude, Copilot, and Codex. |

### What I work with

**AI & agents** · RAG · LangGraph · Tool use · Structured outputs · Agent evaluation  
**Backend** · Python · FastAPI · Flask  
**Data** · PostgreSQL · SQLite · Qdrant  
**Observability** · OpenTelemetry · Arize AX  
**Developer tools** · GitHub · Codex · Claude · GitHub Copilot

### Connect

[LinkedIn](https://www.linkedin.com/in/syedmraza/) · [Explore my repositories](https://github.com/majidraza1228?tab=repositories)
