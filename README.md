# Meridian

**A Python/FastAPI prototype for human-reviewed AI development workflows.**

Meridian explores policy-aware code generation, approval queues, task execution, and enterprise decision records. The repository includes API modules and a browser interface for the workflow.

## Checkout status

The public checkout is an incomplete source snapshot. Python files currently sit at the repository root, while their imports and packaging configuration expect an `app` package. The referenced `app.risk_engine` implementation is also absent, and the server expects a separate `prototype/` directory for its UI.

Those files and paths need to be restored before the documented backend, tests, or Docker image can run. The presence of API routes is not a verified working deployment.

## Workflow represented in the source

1. Configure an enterprise and its development policy.
2. Create a coding task and optionally request an AI-generated draft.
3. Route the task for human approval or intervention.
4. Record workflow decisions and inspect the audit history.

The API gateway reads `OPENAI_API_KEY`; optional model and output-limit settings are documented in [`ai_gateway.py`](ai_gateway.py). Risk-assessment routes reference the missing risk-engine package.

## Code map

| File | Role |
| --- | --- |
| [`main.py`](main.py) | FastAPI routes and application setup |
| [`ai_gateway.py`](ai_gateway.py), [`ai_models.py`](ai_models.py) | AI draft gateway and request/response types |
| [`service.py`](service.py), [`policy.py`](policy.py), [`store.py`](store.py) | Task workflow, policy, and persistence modules |
| [`enterprise_service.py`](enterprise_service.py), [`enterprise_store.py`](enterprise_store.py) | Enterprise workflow and storage modules |
| [`index.html`](index.html), [`style2.css`](style2.css), [`app2.js`](app2.js) | Browser interface files |
| [`test_api.py`](test_api.py), [`test_ai_api.py`](test_ai_api.py), [`test_enterprise_api.py`](test_enterprise_api.py), [`test_risk_engine_api.py`](test_risk_engine_api.py) | Checked-in test modules |
| [`pyproject.toml`](pyproject.toml), [`Dockerfile`](Dockerfile) | Intended package configuration and container build |

## Restore a runnable checkout

The configuration targets Python 3.11 or newer, FastAPI, and Uvicorn. Before installing or starting the service:

- Restore the expected `app/` package, package initializers, and missing `app/risk_engine/` implementation.
- Align the frontend files with the server's `prototype/` static directory.
- Align the test locations with the `tests/` directory configured in `pyproject.toml`.
- Check the Docker build inputs against the restored layout.

Once the missing source and layout are restored, the intended commands are:

```bash
python -m pip install '.[dev]'
uvicorn app.main:app --reload
python -m pytest
```

These commands describe the intended restored layout; they are not runnable instructions for the current snapshot. No implementation has been reconstructed as part of this documentation update.
