# Architecture Documentation

This document explains the technical architecture of the Autonomous Trading Floor system.

## Table of Contents
1. [System Overview](#system-overview)
2. [Component Architecture](#component-architecture)
3. [MCP Server Architecture](#mcp-server-architecture)
4. [Data Flow](#data-flow)
5. [Agent Decision Making](#agent-decision-making)
6. [Database Schema](#database-schema)
7. [Extension Points](#extension-points)

## System Overview

The Autonomous Trading Floor is a multi-agent system where AI traders operate independently to manage portfolios. The system uses the Model Context Protocol (MCP) to provide tools and resources to agents.

### Key Design Principles

1. **Agent Autonomy**: Each trader makes independent decisions
2. **Tool-Based Architecture**: Agents interact with the world through MCP tools
3. **Persistent State**: All state stored in SQLite for durability
4. **Real-time Monitoring**: Live UI showing agent activities
5. **Modular Design**: Easy to add new MCP servers or agents

## Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface (app.py)                  │
│                     Gradio Dashboard                         │
└──────────────────────────┬──────────────────────────────────┘
                           │ Reads from
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  Database Layer (database.py)                │
│  ┌──────────────┬──────────────┬──────────────────────────┐ │
│  │  Accounts    │     Logs     │     Market Cache         │ │
│  └──────────────┴──────────────┴──────────────────────────┘ │
└──────────────────────────┬──────────────────────────────────┘
                           │ Read/Write
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              Trading Floor (trading_floor.py)                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Warren  │  │  George  │  │   Ray    │  │  Cathie  │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
└───────┼─────────────┼──────────────┼─────────────┼──────────┘
        │             │              │             │
        └─────────────┴──────────────┴─────────────┘
                      │
        ┌─────────────┴─────────────────────────┐
        │      Trader Agent (traders.py)         │
        │  ┌──────────────────────────────────┐ │
        │  │  Instructions (templates.py)     │ │
        │  └──────────────────────────────────┘ │
        │  ┌──────────────────────────────────┐ │
        │  │  Researcher Sub-Agent            │ │
        │  └──────────────────────────────────┘ │
        │  ┌──────────────────────────────────┐ │
        │  │  MCP Tool Integration            │ │
        │  └──────────────────────────────────┘ │
        └────────────────┬──────────────────────┘
                         │ Uses
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    MCP Servers (mcp_params.py)               │
│  ┌──────────────────┬───────────────────┬─────────────────┐ │
│  │ Trader Servers   │ Researcher        │ Shared          │ │
│  │ • accounts       │ • fetch           │ • memory        │ │
│  │ • market_data    │ • brave_search    │                 │ │
│  │ • push_notify    │                   │                 │ │
│  └──────────────────┴───────────────────┴─────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## Component Details

### 1. Trading Floor (`trading_floor.py`)

**Responsibilities:**
- Orchestrates all traders
- Manages execution schedule
- Handles market hours checking
- Coordinates parallel agent execution

**Key Functions:**
- `create_traders()`: Instantiates trader agents with strategies
- `run_every_n_minutes()`: Main execution loop
- Registers custom `LogTracer` for monitoring

### 2. Trader Agent (`traders.py`)

**Responsibilities:**
- Manages individual trader lifecycle
- Creates agent with MCP tools
- Alternates between trading and rebalancing
- Handles error recovery

**Key Methods:**
- `create_agent()`: Sets up agent with tools and instructions
- `run_agent()`: Executes one trading cycle
- `run_with_trace()`: Wraps execution with tracing
- `get_account_report()`: Fetches current portfolio state

**Agent Components:**
```python
Agent(
    name="Warren",
    instructions=trader_instructions("Warren"),
    model=get_model("gpt-4o-mini"),
    tools=[researcher_tool],
    mcp_servers=[accounts, market, push]
)
```

### 3. Researcher Sub-Agent

**Responsibilities:**
- Web search for financial news
- Company research
- Knowledge graph management
- Information synthesis

**Tools Available:**
- `brave_web_search`: Search the web
- `fetch`: Fetch and parse web pages
- `create_entities`: Store facts in knowledge graph
- `create_relations`: Link entities
- `search_nodes`: Query knowledge graph

### 4. Accounts System (`accounts.py`)

**Responsibilities:**
- Portfolio management
- Transaction recording
- P&L calculation
- Strategy storage

**Key Classes:**

```python
class Account(BaseModel):
    name: str
    balance: float
    strategy: str
    holdings: dict[str, int]
    transactions: list[Transaction]
    portfolio_value_time_series: list[tuple[str, float]]
```

**Methods:**
- `buy_shares(symbol, quantity, rationale)`: Execute buy order
- `sell_shares(symbol, quantity, rationale)`: Execute sell order
- `calculate_portfolio_value()`: Compute total value
- `report()`: Generate JSON report

### 5. Market Data (`market.py`)

**Responsibilities:**
- Fetch stock prices
- Cache data to avoid rate limits
- Handle multiple API tiers
- Provide fallback pricing

**Price Sources:**
- **Free**: End-of-day via `get_previous_close_agg()`
- **Paid**: 15-min delayed via `get_snapshot_ticker()`
- **Realtime**: Live via `get_last_trade()`

**Caching Strategy:**
```python
@lru_cache(maxsize=2)
def get_market_for_prior_date(today):
    # Caches entire market snapshot
    # Reduces API calls from 1000s to 1 per day
```

## MCP Server Architecture

### MCP Server Types

**1. Local MCP Servers** (run as subprocesses)
- `accounts_server.py`: Account management
- `market_server.py`: Price lookups
- `push_server.py`: Notifications

**2. Package-Based MCP Servers** (via uvx/npx)
- `mcp-server-fetch`: Web page fetching
- `@modelcontextprotocol/server-brave-search`: Web search
- `mcp-memory-libsql`: Knowledge graphs

**3. Remote MCP Servers** (via git)
- `mcp_polygon`: Full Polygon.io API access

### MCP Tool Definition

Example from `accounts_server.py`:

```python
@mcp.tool()
async def buy_shares(name: str, symbol: str, quantity: int, rationale: str) -> str:
    """Buy shares of a stock.

    Args:
        name: Account holder name
        symbol: Stock symbol
        quantity: Number of shares
        rationale: Investment reasoning
    """
    return Account.get(name).buy_shares(symbol, quantity, rationale)
```

### MCP Resource Definition

Example from `accounts_server.py`:

```python
@mcp.resource("accounts://accounts_server/{name}")
async def read_account_resource(name: str) -> str:
    account = Account.get(name.lower())
    return account.report()
```

Resources provide read-only context to agents without requiring tool calls.

## Data Flow

### Trading Cycle Flow

```
1. Scheduler Timer Fires
   │
   ├─→ 2. Check Market Hours
   │      │
   │      ├─→ Market Closed → Skip (if configured)
   │      └─→ Market Open → Continue
   │
   ├─→ 3. Start All Traders (Parallel)
   │      │
   │      ├─→ Warren: Value investing
   │      ├─→ George: Macro trading
   │      ├─→ Ray: Risk parity
   │      └─→ Cathie: Innovation
   │
   ├─→ 4. Each Trader (Independent)
   │      │
   │      ├─→ Read Account Resource
   │      ├─→ Read Strategy Resource
   │      ├─→ Create Agent with MCP Tools
   │      │
   │      ├─→ 5. Agent Reasoning Loop
   │      │      │
   │      │      ├─→ Call Researcher Tool
   │      │      │      │
   │      │      │      ├─→ Brave Search
   │      │      │      ├─→ Fetch Web Pages
   │      │      │      └─→ Update Knowledge Graph
   │      │      │
   │      │      ├─→ Check Stock Prices
   │      │      │      └─→ Market Data MCP
   │      │      │
   │      │      ├─→ Make Trading Decision
   │      │      │
   │      │      ├─→ Execute Trades
   │      │      │      │
   │      │      │      ├─→ Buy Shares Tool
   │      │      │      └─→ Sell Shares Tool
   │      │      │
   │      │      └─→ Send Push Notification
   │      │
   │      └─→ Log All Activity to Database
   │
   └─→ 6. UI Updates (Continuous)
          │
          ├─→ Read Logs from Database
          ├─→ Read Account States
          ├─→ Generate Charts
          └─→ Display in Browser
```

### Data Persistence Flow

```
Agent Action → Tool Call → Database Write → UI Read → Display
```

Example:
```
1. Agent calls buy_shares("Warren", "AAPL", 10, "Good earnings")
2. accounts_server.py executes buy
3. accounts.py updates Account object
4. database.py writes to accounts table
5. database.py writes to logs table
6. app.py polls database every 2 minutes
7. UI updates portfolio value
```

## Agent Decision Making

### Prompt Structure

Each trader receives:

```python
instructions = f"""
You are {name}, a trader on the stock market.
You actively manage your portfolio according to your strategy.
[... tool descriptions ...]
"""

message = f"""
Based on your investment strategy, look for new opportunities.
Use the research tool to find news consistent with your strategy.
Check stock prices and make trading decisions.
Execute trades using the tools.

Your strategy: {strategy}
Your current account: {account}
Current datetime: {datetime.now()}
"""
```

### Reasoning Loop

The OpenAI Agents SDK handles the agentic loop:

```python
await Runner.run(agent, message, max_turns=30)
```

This allows the agent to:
1. **Think**: Analyze the task
2. **Act**: Call tools
3. **Observe**: See tool results
4. **Iterate**: Repeat until done

### Tool Selection

Agents autonomously choose which tools to use:

```
Trader → Researcher → brave_web_search("Amazon stock news")
      → lookup_share_price("AMZN")
      → buy_shares("Warren", "AMZN", 5, "Strong Q4 results")
      → push("Bought 5 AMZN at $180")
```

## Database Schema

### Tables

**accounts**
```sql
CREATE TABLE accounts (
    name TEXT PRIMARY KEY,
    account TEXT  -- JSON: {balance, holdings, transactions, ...}
)
```

**logs**
```sql
CREATE TABLE logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    datetime DATETIME,
    type TEXT,  -- trace|agent|function|generation|response|account
    message TEXT
)
```

**market**
```sql
CREATE TABLE market (
    date TEXT PRIMARY KEY,
    data TEXT  -- JSON: {symbol: price, ...}
)
```

### Account JSON Structure

```json
{
  "name": "warren",
  "balance": 8500.50,
  "strategy": "Value investing...",
  "holdings": {
    "AAPL": 10,
    "GOOGL": 5
  },
  "transactions": [
    {
      "symbol": "AAPL",
      "quantity": 10,
      "price": 180.50,
      "timestamp": "2025-01-15 10:30:00",
      "rationale": "Strong fundamentals"
    }
  ],
  "portfolio_value_time_series": [
    ["2025-01-15 10:30:00", 10000.00],
    ["2025-01-15 11:30:00", 10150.00]
  ]
}
```

## Extension Points

### Adding a New Trader

1. Add to `trading_floor.py`:
```python
names = ["Warren", "George", "Ray", "Cathie", "NewTrader"]
```

2. Add strategy to `reset.py`:
```python
new_strategy = "Your trading strategy..."
Account.get("NewTrader").reset(new_strategy)
```

### Adding a New MCP Server

1. Create server file:
```python
# my_server.py
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("my_server")

@mcp.tool()
async def my_tool(arg: str) -> str:
    """Tool description"""
    return result

if __name__ == "__main__":
    mcp.run(transport='stdio')
```

2. Add to `mcp_params.py`:
```python
trader_mcp_server_params.append(
    {"command": "uv", "args": ["run", "my_server.py"]}
)
```

### Adding a New LLM Model

1. Add API key to `.env`:
```env
MY_MODEL_API_KEY=xxx
```

2. Add client to `traders.py`:
```python
my_client = AsyncOpenAI(
    base_url="https://api.mymodel.com/v1",
    api_key=os.getenv("MY_MODEL_API_KEY")
)
```

3. Update `get_model()`:
```python
def get_model(model_name: str):
    if "mymodel" in model_name:
        return OpenAIChatCompletionsModel(
            model=model_name,
            openai_client=my_client
        )
```

### Customizing Trading Strategy

Edit `templates.py`:

```python
def trader_instructions(name: str):
    return f"""
    You are {name}, a trader with advanced risk management.
    [Add your custom instructions]
    """
```

### Adding Custom Tools

Create a tool function:

```python
def custom_analysis(data: dict) -> str:
    """Analyze trading data"""
    return analysis

# Add to agent
custom_tool = Tool(
    name="analyze",
    description="Analyze data",
    function=custom_analysis
)

agent = Agent(..., tools=[researcher_tool, custom_tool])
```

## Performance Considerations

### API Rate Limits

- **OpenAI**: ~10,000 TPM on free tier
- **Polygon Free**: 5 calls/minute
- **Brave Free**: 2,000 queries/month

**Optimizations:**
- Market data caching (entire market snapshot)
- Knowledge graph for persistent memory
- Configurable execution frequency
- Parallel trader execution

### Database Performance

- Single SQLite file (simple, no server needed)
- Indexes on primary keys
- JSON storage for flexibility
- Suitable for 4-10 traders
- For scale: migrate to PostgreSQL

### Memory Usage

- Each trader: ~100-200 MB
- 4 traders: ~800 MB
- Gradio UI: ~200 MB
- Total: ~1 GB

## Security Considerations

1. **API Keys**: Never commit `.env` file
2. **Database**: No sensitive data in logs
3. **MCP Servers**: Run in isolated subprocesses
4. **File Access**: Sandbox directory for file operations
5. **Rate Limiting**: Built-in delays and caching

## Monitoring and Debugging

### Tracing

Custom `LogTracer` logs all agent activities:
- Trace start/end
- Function calls
- MCP server interactions
- Agent responses

View traces at: https://platform.openai.com/traces

### Logging

Database logs capture:
- Agent decisions
- Tool calls
- Errors
- Performance metrics

Query logs:
```python
from database import read_log
logs = read_log("warren", last_n=100)
```

### Dashboard

Real-time monitoring:
- Portfolio values
- P&L charts
- Recent trades
- Agent activity stream

---

This architecture enables autonomous, scalable, and extensible agent-based trading simulation.
