# Agent Architecture — ai-hedge-fund

**Last updated:** 2026-04-07

## Overview

The system uses a multi-agent architecture orchestrated by LangGraph. Agents communicate through a shared state dictionary (`AgentState`) that accumulates messages, data, and metadata as it flows through the graph.

**Execution pattern:**
```
START → [Analyst Agents in parallel] → Risk Manager → Portfolio Manager → END
```

All agents are registered in `src/utils/analysts.py` (the `ANALYST_CONFIG` dictionary), which serves as the single source of truth for agent discovery, ordering, and metadata.

## State Schema

Defined in `src/graph/state.py`:

```python
class AgentState(TypedDict):
    messages: Annotated[list, operator.add]     # Accumulating message list
    data: Annotated[dict, merge_dicts]          # Shared data dict (tickers, dates, portfolio, signals)
    metadata: Annotated[dict, merge_dicts]      # Metadata for tracking
```

Key fields in `data`:
- `tickers`: list of stock symbols to analyze
- `start_date`, `end_date`: analysis date range
- `portfolio`: current portfolio state (cash, positions, margin)
- `analyst_signals`: dict accumulating each agent's output keyed by agent name

## Agent Categories

### Category 1: Investor Persona Agents (LLM-enhanced)

These agents compute quantitative scores from financial data, then use an LLM to generate a narrative signal. Each mimics a famous investor's philosophy.

| Agent | File | Style | Key Metrics |
|-------|------|-------|-------------|
| Warren Buffett | `warren_buffett.py` | Moat + margin of safety | ROE >15%, D/E <0.5, operating margin >15% |
| Ben Graham | `ben_graham.py` | Deep value, net-net | Current ratio ≥2, NCAV vs market cap, Graham Number |
| Charlie Munger | `charlie_munger.py` | Quality at fair price | Business quality, management, pricing power |
| Bill Ackman | `bill_ackman.py` | Activist contrarian | Catalysts, corporate structure, turnaround potential |
| Cathie Wood | `cathie_wood.py` | Disruptive innovation | Revenue growth, TAM, innovation scoring |
| Michael Burry | `michael_burry.py` | Contrarian deep value | Debt analysis, asset-based valuation, short thesis |
| Peter Lynch | `peter_lynch.py` | Practical GARP | PEG ratio, earnings growth, "ten-bagger" potential |
| Phil Fisher | `phil_fisher.py` | Scuttlebutt quality | R&D, margin trends, management quality |
| Mohnish Pabrai | `mohnish_pabrai.py` | Dhandho / low-risk value | Moat durability, downside protection |
| Stanley Druckenmiller | `stanley_druckenmiller.py` | Macro + growth | Macro trends, asymmetric risk/reward |
| Nassim Taleb | `nassim_taleb.py` | Tail risk / antifragility | Optionality, fat tails, barbell strategy |
| Rakesh Jhunjhunwala | `rakesh_jhunjhunwala.py` | Macro + emerging growth | Economic trends, sector leadership |
| Aswath Damodaran | `aswath_damodaran.py` | DCF valuation | Multi-stage DCF, cost of capital, narrative |

**Common pattern:** Each agent fetches financial metrics and line items via `src/tools/api.py`, runs rule-based scoring functions, then passes the scores + raw data to an LLM with a persona-specific system prompt. The LLM returns a structured `{signal, confidence, reasoning}` object via Pydantic.

### Category 2: Quantitative Agents (Rule-based, no LLM)

These agents produce signals entirely through calculations — no LLM calls.

| Agent | File | Method |
|-------|------|--------|
| Fundamentals | `fundamentals.py` | Scores profitability, growth, health, valuation ratios (0-3 pts each) |
| Technicals | `technicals.py` | 5-strategy ensemble: trend following (EMA), mean reversion (z-score + Bollinger), momentum (multi-period), volatility regime, statistical arbitrage (Hurst exponent) |
| Sentiment | `sentiment.py` | Weighted combination of insider trades (30%) and news sentiment (70%) |
| News Sentiment | `news_sentiment.py` | News-focused sentiment analysis |
| Growth | `growth_agent.py` | Growth trend evaluation |
| Valuation | `valuation.py` | 4-method weighted average: DCF (35%), owner earnings (35%), EV/EBITDA (20%), residual income (10%) |

### Category 3: Risk Manager

**File:** `risk_manager.py`

Not an "analyst" — it runs after all analysts and before the portfolio manager.

**What it does:**
1. Fetches price data and computes 60-day rolling volatility for each ticker
2. Computes correlation matrix across all tickers
3. Calculates volatility-adjusted position limits:
   - <15% annualized vol → 25% of portfolio
   - 15-30% → 12.5-20% (sliding scale)
   - 30-50% → 5-15% (sliding scale)
   - >50% → 10% cap
4. Applies correlation multiplier:
   - ≥0.80 correlation with existing positions → 0.70x (reduce limit 30%)
   - 0.60-0.80 → 0.85x
   - <0.20 → 1.10x (slight increase for diversification)
5. Remaining limit = position limit − current position value, capped by cash

**Output:** Per-ticker `remaining_position_limit` and `current_price` added to state.

### Category 4: Portfolio Manager

**File:** `portfolio_manager.py`

Final decision-maker. Receives all analyst signals + risk limits.

**What it does:**
1. Pre-computes allowed actions for each ticker (what can be bought, sold, shorted, covered) based on cash, margin, position limits, and current holdings
2. Pre-fills "hold" for tickers with no actionable trades
3. Sends only actionable tickers to the LLM with compact signal summaries
4. LLM returns action + quantity for each ticker
5. All quantities are validated against pre-computed constraints

**Output:** Dict of `{action, quantity, confidence, reasoning}` per ticker.

## Data Flow Diagram

```
                    ┌─────────────────────────┐
                    │   Financial Data APIs    │
                    │  (financialdatasets.ai)  │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    Data Layer + Cache    │
                    │   (src/tools/api.py)     │
                    └────────────┬────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
  ┌─────▼─────┐           ┌─────▼─────┐           ┌─────▼─────┐
  │ Persona   │           │ Quant     │           │ Sentiment │
  │ Agents    │           │ Agents    │           │ Agents    │
  │ (13)      │           │ (4)       │           │ (2)       │
  └─────┬─────┘           └─────┬─────┘           └─────┬─────┘
        │                        │                        │
        │  {signal, confidence, reasoning}                │
        └────────────────────────┼────────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │     Risk Manager        │
                    │  (position limits)      │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Portfolio Manager     │
                    │  (trading orders)       │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Output / Execution    │
                    │  (display or backtest)  │
                    └─────────────────────────┘
```

## Signal Format

Every analyst agent writes its output to `state["data"]["analyst_signals"][agent_key]`:

```python
{
    "signal": "bullish" | "bearish" | "neutral",
    "confidence": 0-100,       # percentage
    "reasoning": "..."         # string or dict with analysis details
}
```

The portfolio manager reads all signals as a flat dict of `{agent_key: {signal, confidence}}` pairs.

## LLM Integration Patterns

The codebase uses three distinct patterns for LLM integration:

1. **No LLM (pure rules):** Fundamentals, Technicals, Sentiment. All scoring is deterministic. Fastest, most reproducible.

2. **LLM for reasoning only:** Warren Buffett, Ben Graham, etc. Quantitative scores are computed first; the LLM interprets the scores and generates a narrative signal. The LLM can override the rule-based score, but the prompts are designed to anchor it in the data.

3. **LLM for decision synthesis:** Portfolio Manager. Pre-computed constraints limit what the LLM can do (it cannot exceed position limits or buy more than cash allows), but the LLM makes the final action/quantity decision within those bounds.

## Customization Points

### Adding a New Agent
1. Create a new file in `src/agents/` following the pattern of an existing agent
2. Register it in `src/utils/analysts.py` by adding an entry to `ANALYST_CONFIG`
3. The orchestration layer will automatically include it when selected

### Changing LLM Providers
- Edit `.env` to set the desired provider's API key
- Models are defined in `src/llm/api_models.json` and `src/llm/ollama_models.json`
- The CLI will prompt you to select a model interactively

### Modifying Agent Logic
- Persona agents: Edit the system prompt and scoring thresholds in the agent file
- Quant agents: Adjust the scoring rules, thresholds, and weights directly in code
- Risk manager: Modify volatility bands and correlation multipliers
- Portfolio manager: Adjust the constraint logic or LLM prompt

### Changing Data Sources
- All financial data flows through `src/tools/api.py`
- To use a different data provider, replace the API functions while keeping the same return types (Pydantic models in `src/data/models.py`)
