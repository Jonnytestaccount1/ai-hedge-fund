# Repository Overview — ai-hedge-fund

**Last updated:** 2026-04-07
**Source:** https://github.com/virattt/ai-hedge-fund
**License:** MIT

## What This System Does

This is a proof-of-concept AI-powered hedge fund that uses multiple LLM-based "analyst" agents to generate buy/sell/short/cover signals for a set of stock tickers. It is designed for **educational and research purposes only** — it does not execute real trades.

The system works like a simulated investment committee: each analyst agent independently researches a stock using financial data (fundamentals, technicals, news, insider trades), produces a signal (bullish / bearish / neutral) with a confidence score, and passes that signal forward. A risk manager calculates position limits based on volatility and correlation. A portfolio manager then synthesizes all signals into concrete trading orders, respecting cash, margin, and risk constraints.

The system can be run in three modes: CLI one-shot analysis, CLI backtesting over a date range, and a full-stack web application with a React frontend and FastAPI backend.

## Repository Structure

```
ai-hedge-fund/
├── src/                        # Core Python package
│   ├── main.py                 # CLI entry point — builds and runs the LangGraph workflow
│   ├── backtester.py           # CLI entry point for backtesting
│   ├── agents/                 # All analyst, risk, and portfolio agents
│   │   ├── warren_buffett.py   # 13 investor-persona agents
│   │   ├── fundamentals.py     # 4 quantitative/technical agents
│   │   ├── risk_manager.py     # Volatility + correlation risk sizing
│   │   ├── portfolio_manager.py# Final order generation
│   │   └── ...
│   ├── backtesting/            # Backtesting engine and supporting modules
│   │   ├── engine.py           # Main backtest loop
│   │   ├── controller.py       # Agent invocation wrapper
│   │   ├── portfolio.py        # Portfolio state (long/short positions, margin)
│   │   ├── trader.py           # Trade executor
│   │   ├── metrics.py          # Sharpe, Sortino, max drawdown
│   │   ├── cli.py              # Backtester CLI argument handling
│   │   └── types.py            # TypedDicts for backtest data
│   ├── cli/                    # CLI input parsing and interactive prompts
│   ├── data/                   # Pydantic models for financial data
│   ├── graph/                  # LangGraph state definition
│   ├── llm/                    # LLM provider abstraction (13+ providers)
│   ├── tools/                  # Financial data API client (financialdatasets.ai)
│   └── utils/                  # Analyst registry, display helpers, LLM utils
├── app/                        # Full-stack web application
│   ├── backend/                # FastAPI backend
│   │   ├── main.py             # App entry point, CORS, DB setup
│   │   ├── services/           # Graph builder, agent service, backtest service
│   │   ├── routes/             # API endpoints
│   │   ├── database/           # SQLAlchemy models and connection
│   │   ├── models/             # Pydantic schemas for API
│   │   └── repositories/       # Data access layer
│   ├── frontend/               # React + Vite + Tailwind frontend
│   └── run.sh / run.bat        # One-command startup scripts
├── docker/                     # Docker configuration
├── tests/                      # Pytest test suite (backtesting focused)
├── pyproject.toml              # Poetry project configuration
└── .env.example                # Environment variable template
```

## Major Components

### 1. Analyst Agents (src/agents/)
19 agents total: 13 investor-persona agents (Buffett, Graham, Munger, etc.), plus 6 quantitative agents (fundamentals, technicals, sentiment, valuation, growth, news sentiment). Each outputs a standardized signal: `{signal, confidence, reasoning}`.

### 2. Risk Manager (src/agents/risk_manager.py)
Calculates per-ticker position limits using 60-day rolling volatility and cross-ticker correlation. Adjusts limits down for high-vol or highly correlated positions.

### 3. Portfolio Manager (src/agents/portfolio_manager.py)
Synthesizes all analyst signals into concrete buy/sell/short/cover orders. Pre-computes allowed actions and quantity constraints before invoking the LLM for final decisions.

### 4. Orchestration (src/main.py + src/graph/)
Uses LangGraph (LangChain's graph framework) to wire agents into a DAG: analysts run in parallel → risk manager → portfolio manager. State accumulates via a shared `AgentState` dict.

### 5. Financial Data Layer (src/tools/api.py + src/data/)
API client for financialdatasets.ai with built-in rate-limit retries and disk caching. Provides OHLCV prices, financial metrics, line items, insider trades, and news.

### 6. Backtesting Engine (src/backtesting/)
Iterates over business days in a date range, running the full agent pipeline each day, executing trades, and tracking portfolio value, exposures, and performance metrics.

### 7. Web Application (app/)
FastAPI backend + React frontend. The backend builds the same LangGraph workflow and runs it async. Stores flows, API keys, and run history in SQLite. The frontend provides a visual flow editor and results dashboard.

### 8. LLM Provider Layer (src/llm/)
Supports 13+ LLM providers: OpenAI, Anthropic, Google, Groq, DeepSeek, xAI, Azure OpenAI, Ollama (local), OpenRouter, GigaChat, and more. Models are configured via JSON files and instantiated through a factory function.

## External Dependencies

### Required API Keys
- **Financial data:** `FINANCIAL_DATASETS_API_KEY` (financialdatasets.ai) — powers all market data
- **At least one LLM provider:** OpenAI, Anthropic, Groq, DeepSeek, Google, xAI, GigaChat, or OpenRouter

### Optional
- **Ollama** for local LLM inference (no API key needed, but requires local Ollama installation)
- **Azure OpenAI** for enterprise Azure deployments

## Technology Stack
- **Python 3.11+** with Poetry for dependency management
- **LangChain + LangGraph** for agent orchestration
- **Pydantic** for data validation
- **FastAPI** for web backend
- **SQLAlchemy + Alembic** for database
- **React + Vite + Tailwind** for web frontend
- **Pandas / NumPy / Matplotlib** for data analysis and visualization
