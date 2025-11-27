# Autonomous Trading Floor

An advanced AI agent simulation featuring 4 autonomous traders powered by the Model Context Protocol (MCP). Watch AI agents research markets, make trading decisions, and manage portfolios in real-time through a beautiful web dashboard.

![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## Features

- **4 Autonomous AI Traders** with distinct investment strategies:
  - **Warren**: Value investing inspired by Warren Buffett
  - **George**: Aggressive macro trading inspired by George Soros
  - **Ray**: Systematic risk parity inspired by Ray Dalio
  - **Cathie**: Disruptive innovation/crypto ETFs inspired by Cathie Wood

- **Multiple MCP Servers** providing 44+ tools:
  - Account management (buy/sell shares, portfolio tracking)
  - Real-time market data via Polygon.io
  - Web search and research via Brave Search
  - Knowledge graph memory for learning over time
  - Push notifications for trade alerts
  - Web scraping capabilities

- **Real-time Dashboard**: Gradio-powered UI showing:
  - Live portfolio values and P&L
  - Performance charts
  - Holdings and transaction history
  - Agent activity logs with color-coded events

- **Multi-Model Support**: OpenAI, DeepSeek, Gemini, and Grok
- **Persistent Memory**: SQLite database for accounts, trades, and market data
- **Configurable**: Flexible scheduling, market hours detection, and more

## Screenshots

The dashboard displays real-time trading activity, portfolio performance, and agent decision-making processes.

## Prerequisites

- Python 3.11 or higher
- Node.js and npm (for JavaScript-based MCP servers)
- uv (Python package manager)
- OpenAI API key
- Polygon.io API key (free tier available)
- Brave Search API key (free tier available)
- Pushover account (optional, for notifications)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/autonomous-trading-floor.git
cd autonomous-trading-floor
```

### 2. Install Python Dependencies

Install `uv` if you haven't already:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Install project dependencies:

```bash
uv sync
```

Or using pip:

```bash
pip install -r requirements.txt
```

### 3. Install Node.js Dependencies

Ensure you have Node.js and npm installed. The MCP servers will use `npx` and `uvx` to run.

### 4. Set Up API Keys

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and add your API keys:

```env
# Required
OPENAI_API_KEY=your_openai_key_here
POLYGON_API_KEY=your_polygon_key_here
BRAVE_API_KEY=your_brave_key_here

# Optional
PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_app_token
DEEPSEEK_API_KEY=your_deepseek_key
GOOGLE_API_KEY=your_google_key
GROK_API_KEY=your_grok_key
OPENROUTER_API_KEY=your_openrouter_key

# Configuration
POLYGON_PLAN=free  # Options: free, paid, realtime
RUN_EVERY_N_MINUTES=60
RUN_EVEN_WHEN_MARKET_IS_CLOSED=false
USE_MANY_MODELS=false  # Use different LLMs for each trader
```

### 5. Get Your API Keys

- **OpenAI**: https://platform.openai.com/api-keys
- **Polygon.io**: https://polygon.io (free tier available)
- **Brave Search**: https://brave.com/search/api/ (free tier available)
- **Pushover** (optional): https://pushover.net/

### 6. Initialize the Traders

Run the reset script to set up initial trader accounts:

```bash
uv run reset.py
```

## Usage

### Running the Complete System

**Terminal 1** - Start the dashboard:

```bash
uv run app.py
```

The dashboard will open in your browser at `http://localhost:7860`

**Terminal 2** - Start the trading floor:

```bash
uv run trading_floor.py
```

The agents will begin trading every hour (or as configured).

### Running Individual Labs

Explore the learning labs in sequence:

```bash
jupyter notebook 1_lab1.ipynb  # MCP basics
jupyter notebook 2_lab2.ipynb  # Building MCP servers
jupyter notebook 3_lab3.ipynb  # Multiple MCP types
jupyter notebook 4_lab4.ipynb  # Single autonomous trader
jupyter notebook 5_lab5.ipynb  # Complete trading floor
```

### Running a Single Trader

```python
from traders import Trader
import asyncio

trader = Trader("Warren")
asyncio.run(trader.run())
```

## Project Structure

```
autonomous-trading-floor/
├── 1_lab1.ipynb              # Lab 1: MCP introduction
├── 2_lab2.ipynb              # Lab 2: Building MCP servers
├── 3_lab3.ipynb              # Lab 3: Multiple MCP types
├── 4_lab4.ipynb              # Lab 4: Single trader
├── 5_lab5.ipynb              # Lab 5: Trading floor
├── accounts.py               # Portfolio management
├── accounts_client.py        # MCP client for accounts
├── accounts_server.py        # MCP server for accounts
├── app.py                    # Gradio dashboard
├── database.py               # SQLite persistence
├── market.py                 # Stock price fetching
├── market_server.py          # MCP server for market data
├── mcp_params.py             # MCP server configurations
├── push_server.py            # Push notification MCP server
├── reset.py                  # Initialize trader strategies
├── templates.py              # Agent prompt templates
├── tracers.py                # Custom trace logging
├── traders.py                # Trader agent implementation
├── trading_floor.py          # Main orchestrator
├── util.py                   # UI utilities
├── memory/                   # Knowledge graph databases
├── sandbox/                  # Sandbox for file operations
├── requirements.txt          # Python dependencies
├── .env.example              # Environment variables template
└── README.md                 # This file
```

## Configuration Options

### Environment Variables

- `RUN_EVERY_N_MINUTES`: How often traders execute (default: 60)
- `RUN_EVEN_WHEN_MARKET_IS_CLOSED`: Run 24/7 or only during market hours (default: false)
- `USE_MANY_MODELS`: Use different LLM models for each trader (default: false)
- `POLYGON_PLAN`: Polygon.io subscription level (free/paid/realtime)

### Polygon.io Plans

- **Free**: End-of-day prices (previous close)
- **Paid ($29/mo)**: 15-minute delayed prices + additional APIs
- **Realtime**: Live prices (for high-frequency trading)

## How It Works

1. **Trading Floor** orchestrates 4 trader agents running in parallel
2. Each **Trader** has:
   - A unique investment strategy
   - A **Researcher** sub-agent for market research
   - Access to multiple MCP servers (44+ tools)
   - Persistent memory via knowledge graphs
3. Traders alternate between:
   - **Trading**: Finding new opportunities
   - **Rebalancing**: Adjusting existing positions
4. All activity is:
   - Logged to SQLite database
   - Displayed in real-time UI
   - Traced via OpenAI tracing
   - Optionally sent as push notifications

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Trading Floor                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │
│  │  Warren  │ │  George  │ │   Ray    │ │  Cathie  │  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘  │
└───────┼────────────┼─────────────┼────────────┼─────────┘
        │            │             │            │
        └────────────┴─────────────┴────────────┘
                     │
        ┌────────────┴────────────────────────┐
        │         MCP Servers                 │
        ├─────────────────────────────────────┤
        │ • Accounts (buy/sell/balance)       │
        │ • Market Data (Polygon.io)          │
        │ • Researcher (Brave + Fetch)        │
        │ • Memory (Knowledge Graph)          │
        │ • Push Notifications                │
        └─────────────────────────────────────┘
                     │
        ┌────────────┴────────────────────────┐
        │      SQLite Database                │
        │  • Accounts & Transactions          │
        │  • Market Data Cache                │
        │  • Activity Logs                    │
        │  • Knowledge Graphs                 │
        └─────────────────────────────────────┘
```

## Educational Labs

This project includes 5 progressive Jupyter notebooks teaching MCP concepts:

1. **Lab 1**: Using pre-built MCP servers (fetch, playwright, filesystem)
2. **Lab 2**: Building your own MCP server and client
3. **Lab 3**: Three types of MCP servers (local, local+web, remote)
4. **Lab 4**: Creating a single autonomous trader
5. **Lab 5**: Building the complete trading floor with UI

## Important Notes

- This is a **simulation for educational purposes**
- **DO NOT use for actual trading decisions**
- Monitor your API usage and costs
- Free API tiers have rate limits
- The system can run continuously - set `RUN_EVERY_N_MINUTES` appropriately

## Troubleshooting

### Windows Users

MCP servers have known issues on Windows. Use WSL (Windows Subsystem for Linux):

1. Install WSL: https://learn.microsoft.com/en-us/windows/wsl/install
2. Follow Linux installation steps inside WSL

### Node.js Issues

If `npx` commands hang or fail:

```bash
# Install Playwright browsers
npx playwright install

# Install Node.js dependencies globally
npm install -g @modelcontextprotocol/server-filesystem
npm install -g @playwright/mcp
```

### Rate Limiting

If you hit Polygon.io rate limits with the free tier:
- The system caches end-of-day data automatically
- Consider upgrading to paid plan
- Increase `RUN_EVERY_N_MINUTES` to reduce API calls

## Contributing

Contributions are welcome! Areas for improvement:

- Additional trading strategies
- More MCP server integrations
- Enhanced UI features
- Better risk management
- Backtesting capabilities
- More asset classes (options, futures, crypto)

## License

MIT License - see LICENSE file for details

## Acknowledgments

- Built with [OpenAI Agents SDK](https://github.com/openai/openai-agents-sdk)
- Uses [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- Market data from [Polygon.io](https://polygon.io)
- Web search via [Brave Search API](https://brave.com/search/api/)
- UI powered by [Gradio](https://gradio.app)

## Links

- OpenAI Tracing: https://platform.openai.com/traces
- MCP Documentation: https://modelcontextprotocol.io/
- MCP Marketplaces:
  - https://mcp.so
  - https://glama.ai/mcp
  - https://smithery.ai/

## Support

For issues and questions:
- Open an issue on GitHub
- Check the lab notebooks for detailed explanations
- Review OpenAI Agents SDK documentation

---

**Disclaimer**: This is an educational project demonstrating AI agent capabilities. It is not financial advice and should not be used for real trading decisions. Past performance does not guarantee future results.
