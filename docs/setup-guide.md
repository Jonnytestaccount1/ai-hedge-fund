# Setup Guide — ai-hedge-fund

**Last updated:** 2026-04-07

This guide walks you through getting the AI Hedge Fund running locally in both CLI and web app modes.

## Prerequisites

- **Python 3.11** (3.13+ has known compatibility issues with some dependencies)
- **Poetry** (Python dependency manager)
- **Node.js 18+** and **npm** (only needed for the web app)
- **Git**

## Step 1: Clone and Enter the Repository

```bash
git clone https://github.com/virattt/ai-hedge-fund.git
cd ai-hedge-fund
```

## Step 2: Install Poetry (if not already installed)

```bash
curl -sSL https://install.python-poetry.org | python3 -
```

Verify: `poetry --version`

## Step 3: Install Python Dependencies

```bash
poetry install
```

This installs all packages defined in `pyproject.toml`, including LangChain, LangGraph, FastAPI, Pandas, and all LLM provider libraries.

## Step 4: Configure API Keys

```bash
cp .env.example .env
```

Edit `.env` and add your keys. At minimum you need:

1. **A financial data key:**
   ```
   FINANCIAL_DATASETS_API_KEY=your-key-here
   ```
   Get one at: https://financialdatasets.ai

2. **At least one LLM provider key** (pick one or more):
   ```
   OPENAI_API_KEY=your-key          # GPT-4o, GPT-4o-mini
   ANTHROPIC_API_KEY=your-key       # Claude models
   GROQ_API_KEY=your-key            # Fast inference (Llama, Mixtral)
   DEEPSEEK_API_KEY=your-key        # DeepSeek models
   GOOGLE_API_KEY=your-key          # Gemini models
   XAI_API_KEY=your-key             # xAI / Grok models
   OPENROUTER_API_KEY=your-key      # Multi-provider router
   ```

**Alternative — local LLMs via Ollama:** Install Ollama (https://ollama.ai), pull a model (`ollama pull llama3`), and use the `--ollama` flag. No API key needed.

## Running the System

### Mode 1: CLI — One-Shot Analysis

Run the hedge fund agents against specific tickers for today's date:

```bash
poetry run python src/main.py --ticker AAPL,MSFT,NVDA
```

Options:
- `--start-date 2024-01-01` and `--end-date 2024-03-01` — analyze a specific date range
- `--ollama` — use local Ollama models instead of cloud APIs
- `--model <model-name>` — specify a particular model

The CLI will interactively prompt you to select which analysts to use and which LLM model to run.

### Mode 2: CLI — Backtesting

Simulate trading over a historical period and measure performance:

```bash
poetry run python src/backtester.py --ticker AAPL,MSFT,NVDA
```

Same flags apply (`--ollama`, `--start-date`, `--end-date`). The backtester:
1. Iterates over each business day in the range
2. Runs all selected analysts each day
3. Executes the portfolio manager's trades
4. Reports Sharpe ratio, Sortino ratio, max drawdown, and portfolio value over time

You can also use the Poetry script shortcut:
```bash
poetry run backtester --ticker AAPL,MSFT,NVDA
```

### Mode 3: Web Application

The easiest way — a visual interface for building agent workflows and viewing results.

**Quick start:**
```bash
cd app
./run.sh     # macOS/Linux
# or
run.bat      # Windows
```

This script will:
- Check for required tools (Node.js, Python, Poetry)
- Install dependencies if needed
- Start the FastAPI backend on port 8000
- Start the React frontend on port 5173
- Open your browser to http://localhost:5173

**Manual start (if the script doesn't work):**

Terminal 1 — Backend:
```bash
poetry run uvicorn app.backend.main:app --host 0.0.0.0 --port 8000 --reload
```

Terminal 2 — Frontend:
```bash
cd app/frontend
npm install
npm run dev
```

Access at: http://localhost:5173
API docs at: http://localhost:8000/docs

## Troubleshooting

### "uvicorn: command not found"
Make sure you're running inside the Poetry virtualenv:
```bash
poetry run uvicorn ...
```

### Python version issues
Python 3.11 is recommended. Version 3.13+ may cause issues with some native dependencies. Check with:
```bash
python3 --version
```

### Missing API keys at runtime
The system will raise an error if the selected LLM provider's API key is not set. Double-check your `.env` file and ensure the key names match exactly.

### Rate limiting from financial data API
The API client has built-in retry logic for HTTP 429 (rate limit) responses. If you see persistent rate-limit errors, reduce the number of tickers or increase time between runs. Data is cached locally to reduce API calls.

### Port conflicts
If port 8000 or 5173 is in use, kill the existing process or change the port in the startup commands.

## Data Caching

The financial data API client caches responses locally (in `src/data/cache.py`). This means repeated runs for the same tickers and date ranges will not re-fetch data, saving API quota and speeding up iteration.

## What Gets Created

- **SQLite database** (`hedge_fund.db`) — created on first web app startup in the project root. Stores saved flows, API key references, and run history.
- **Cache files** — stored locally for financial data API responses.
