# Financial Advisor Agents

## Project Overview
The **Financial Advisor** is a multi-agent AI system designed to assist human financial advisors. It orchestrates a team of specialized sub-agents to analyze markets, develop trading strategies, plan execution, and evaluate risks.

**Core Components:**
*   **Data Analyst Agent:** Gathers and reports market analysis for specific tickers using Google Search.
*   **Trading Analyst Agent:** Develops trading strategies based on market analysis and user risk tolerance.
*   **Execution Agent:** Creates detailed plans for implementing trading strategies.
*   **Risk Evaluation Agent:** detailed risk analysis of strategies and execution plans.

**Key Technologies:**
*   **Language:** Python 3.10+
*   **Frameworks:** `google-adk`, `google-genai`, `google-cloud-aiplatform`
*   **Package Manager:** `uv`
*   **Cloud Platform:** Google Cloud Platform (Vertex AI)

## Building and Running

The project is managed using `uv`.

### Prerequisites
*   Python 3.10+
*   `uv` installed (`curl -LsSf https://astral.sh/uv/install.sh | sh`)
*   Google Cloud Platform project with Vertex AI enabled.
*   Authenticated Google Cloud CLI (`gcloud auth application-default login`).

### Installation
Navigate to `src/agentbackend`:
```bash
cd src/agentbackend
uv sync
```

### Running Locally
To run the agent interactively:
```bash
# Command Line Interface
adk run financial_advisor

# Web Interface
adk web
```

### Running Tests
To run the test suite and evaluations:
```bash
# Install dev dependencies
uv sync --dev

# Run functionality tests
uv run pytest tests

# Run evaluations
uv run pytest eval
```

## Deployment

The agent can be deployed to Vertex AI Agent Engine.

**Deploy:**
```bash
uv sync --group deployment
uv run deployment/deploy.py --create
```

**List Deployed Agents:**
```bash
uv run deployment/deploy.py --list
```

**Delete Agent:**
```bash
uv run deployment/deploy.py --delete --resource_id=${AGENT_ENGINE_ID}
```

## Development Conventions

*   **Code Style:** Adheres to `ruff` and `black` formatting standards.
*   **Type Checking:** Uses `mypy` for static type checking.
*   **Linting:** Configured via `pyproject.toml` (using `ruff`).
*   **Testing:** Uses `pytest` for unit and integration testing.

## Key Files & Directories

*   **`src/agentbackend/`**: Root directory for the Python project.
    *   **`financial_advisor/`**: Main package containing the agent logic.
        *   **`agent.py`**: Entry point for the Financial Advisor agent.
        *   **`sub_agents/`**: Contains implementations for `data_analyst`, `trading_analyst`, etc.
    *   **`deployment/`**: Scripts for deploying to Vertex AI (`deploy.py`).
    *   **`eval/`**: Evaluation scripts and data (`financial-advisor.test.json`).
    *   **`tests/`**: Unit tests (`test_agents.py`).
    *   **`pyproject.toml`**: Project configuration, dependencies, and tool settings.
