# SQLoptimize

An LLM-assisted SQL optimization workbench with **LangGraph orchestration**, database execution-plan tools, candidate validation, and iterative refinement.

## Workflow

```text
Input SQL
    ↓
Inspect execution plans and database statistics
    ↓
Generate candidate rewrites with an LLM
    ↓
Check candidates and repair invalid rewrites
    ↓
Compare estimated query costs
    ↓
Produce an optimization report
```

The backend represents the optimization process as a stateful graph. It combines database tools, model-generated rewrites, equivalence checks, and recovery paths for failed candidates. Equivalence checking includes a SQLSolver integration and an LLM fallback; the fallback is a model judgment rather than a formal proof.

## Architecture

| Component | Implementation |
| --- | --- |
| Workflow | LangGraph state graph in [`backend/src/graph/graph.py`](backend/src/graph/graph.py) |
| Agent nodes | Candidate generation, SQL repair, and final-report generation in [`backend/src/graph/agent/`](backend/src/graph/agent/) |
| Database tools | Execution-plan inspection, database statistics, and cost comparison in [`backend/src/graph/tools/`](backend/src/graph/tools/) |
| API | FastAPI backend in [`backend/`](backend/) |
| Interface | Next.js / React interface using assistant-ui in [`frontend/`](frontend/) |
| Deployment files | Container-related configuration in [`docker/`](docker/) |

## Development

- [Backend documentation](backend/README.md)
- [Backend package configuration](backend/pyproject.toml)
- [Frontend documentation](frontend/README.md)

Running the application requires a configured language-model provider and a supported database. Keep provider credentials and database connection details in local configuration.
