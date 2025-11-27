# Setup Guide - Autonomous Trading Floor

This guide will walk you through setting up the Autonomous Trading Floor project step by step.

## Table of Contents
1. [System Requirements](#system-requirements)
2. [Getting API Keys](#getting-api-keys)
3. [Installation Steps](#installation-steps)
4. [Configuration](#configuration)
5. [First Run](#first-run)
6. [Troubleshooting](#troubleshooting)

## System Requirements

### Operating System
- **macOS**: Fully supported
- **Linux**: Fully supported
- **Windows**: Use WSL (Windows Subsystem for Linux) - see [WSL Setup](#windows-wsl-setup)

### Software Prerequisites
- **Python 3.11+**: [Download](https://www.python.org/downloads/)
- **Node.js 18+**: [Download](https://nodejs.org/)
- **npm**: Comes with Node.js
- **uv** (recommended): Python package manager

## Getting API Keys

### 1. OpenAI API Key (Required)

1. Go to https://platform.openai.com/api-keys
2. Sign up or log in
3. Click "Create new secret key"
4. Copy the key (starts with `sk-proj-...`)
5. Note: You'll need credits on your account

**Cost estimate**: ~$0.50-$2.00 per hour depending on usage

### 2. Polygon.io API Key (Required)

1. Go to https://polygon.io
2. Sign up for an account
3. Choose a plan:
   - **Free**: End-of-day prices (recommended for testing)
   - **Paid** ($29/mo): 15-minute delayed prices
   - **Realtime**: Live prices
4. Navigate to "Keys" in the dashboard
5. Click "New Key" and copy it

### 3. Brave Search API Key (Required)

1. Go to https://brave.com/search/api/
2. Sign up for an account
3. Get your free API key (2,000 queries/month free)
4. Copy the key

### 4. Pushover (Optional - for notifications)

1. Go to https://pushover.net/
2. Sign up ($5 one-time fee per platform)
3. Create an application
4. Note your User Key and API Token

### 5. Additional Model Providers (Optional)

Only needed if you set `USE_MANY_MODELS=true`:

- **DeepSeek**: https://platform.deepseek.com/
- **Google Gemini**: https://ai.google.dev/
- **Grok (X.AI)**: https://x.ai/
- **OpenRouter**: https://openrouter.ai/

## Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/autonomous-trading-floor.git
cd autonomous-trading-floor
```

### Step 2: Install uv (Recommended)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Or on Windows:
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Step 3: Install Python Dependencies

Using uv (recommended):
```bash
uv sync
```

Or using pip:
```bash
pip install -r requirements.txt
```

### Step 4: Install Node.js Dependencies

The MCP servers use npx, which comes with Node.js. Verify installation:

```bash
node --version  # Should be 18+
npm --version
```

Install Playwright (for web scraping):
```bash
npx playwright install
```

### Step 5: Create Environment File

```bash
cp .env.example .env
```

Edit `.env` with your favorite text editor and add your API keys:

```bash
nano .env  # or vim, code, etc.
```

Minimum required configuration:
```env
OPENAI_API_KEY=sk-proj-your_key_here
POLYGON_API_KEY=your_polygon_key
BRAVE_API_KEY=your_brave_key
```

### Step 6: Initialize the System

Run the reset script to create trader accounts:

```bash
uv run reset.py
```

This creates 4 trader accounts with initial strategies.

## Configuration

### Basic Configuration

Edit your `.env` file:

```env
# How often traders run (in minutes)
RUN_EVERY_N_MINUTES=60

# Run outside market hours?
RUN_EVEN_WHEN_MARKET_IS_CLOSED=false

# Use different models for each trader?
USE_MANY_MODELS=false

# Polygon plan level
POLYGON_PLAN=free  # or 'paid' or 'realtime'
```

### Advanced Configuration

**For Lower API Costs:**
- Increase `RUN_EVERY_N_MINUTES` to 120 or more
- Keep `USE_MANY_MODELS=false`
- Use `POLYGON_PLAN=free`

**For More Aggressive Trading:**
- Decrease `RUN_EVERY_N_MINUTES` to 30 or 15
- Set `RUN_EVEN_WHEN_MARKET_IS_CLOSED=true`
- Upgrade to `POLYGON_PLAN=paid` or `realtime`

**For Testing Multiple Models:**
- Set `USE_MANY_MODELS=true`
- Add API keys for DeepSeek, Gemini, and Grok

## First Run

### Terminal 1: Start the Dashboard

```bash
uv run app.py
```

The dashboard will open automatically in your browser at `http://localhost:7860`

You should see:
- 4 trader panels (Warren, George, Ray, Cathie)
- Empty portfolio charts
- $10,000 starting balance for each

### Terminal 2: Start the Trading Floor

```bash
uv run trading_floor.py
```

You should see:
```
Starting scheduler to run every 60 minutes
```

The traders will immediately begin:
1. Researching market opportunities
2. Making trading decisions
3. Executing trades
4. Logging all activity

Watch the dashboard update in real-time!

### Stopping the System

Press `Ctrl+C` in each terminal to stop gracefully.

## Testing Individual Components

### Test the Accounts System

```bash
uv run python
```

```python
from accounts import Account

account = Account.get("TestUser")
account.deposit(10000)
account.buy_shares("AAPL", 5, "Testing")
print(account.report())
```

### Test Market Data

```bash
uv run python
```

```python
from market import get_share_price

price = get_share_price("AAPL")
print(f"Apple price: ${price}")
```

### Test a Single Trader

```bash
uv run python
```

```python
from traders import Trader
import asyncio

trader = Trader("Warren")
asyncio.run(trader.run())
```

## Running the Jupyter Labs

To understand how everything works, go through the labs in order:

```bash
jupyter notebook
```

Then open:
1. `1_lab1.ipynb` - MCP basics
2. `2_lab2.ipynb` - Building MCP servers
3. `3_lab3.ipynb` - Multiple MCP types
4. `4_lab4.ipynb` - Single trader
5. `5_lab5.ipynb` - Complete system

## Troubleshooting

### Windows: WSL Setup

MCP servers don't work natively on Windows. Use WSL:

```powershell
wsl --install
```

Then follow the Linux installation steps inside WSL.

### Node.js Issues

**Symptom**: `npx` commands hang or fail

**Solution**:
```bash
# Install Playwright browsers
npx playwright install

# Check Node version
node --version  # Should be 18+

# Clear npm cache
npm cache clean --force
```

### Polygon API Rate Limiting

**Symptom**: "Rate limit exceeded" errors

**Solutions**:
- The system automatically caches end-of-day data
- Increase `RUN_EVERY_N_MINUTES`
- Upgrade to paid plan
- Reduce number of traders

### OpenAI API Errors

**Symptom**: "Insufficient quota" or "Rate limit"

**Solutions**:
- Add credits to your OpenAI account
- Reduce `MAX_TURNS` in `traders.py`
- Increase `RUN_EVERY_N_MINUTES`
- Use fewer traders (comment out in `trading_floor.py`)

### Database Locked Errors

**Symptom**: "Database is locked"

**Solutions**:
```bash
# Stop all processes
pkill -f "trading_floor.py"
pkill -f "app.py"

# Restart
uv run app.py
# Then in another terminal:
uv run trading_floor.py
```

### Memory/Knowledge Graph Issues

**Symptom**: Errors with knowledge graph tools

**Solutions**:
```bash
# Clear knowledge graphs
rm memory/*.db

# Restart the system
```

### Gradio UI Not Loading

**Symptom**: Dashboard won't open

**Solutions**:
```bash
# Check if port 7860 is in use
lsof -i :7860

# Kill the process
kill -9 <PID>

# Or use a different port
uv run python -c "import gradio as gr; from app import create_ui; create_ui().launch(server_port=7861)"
```

## Monitoring Costs

### OpenAI
- Check usage: https://platform.openai.com/usage
- Set usage limits in your account

### Polygon.io
- Free tier: 5 API calls/minute
- Check usage in dashboard

### Brave Search
- Free tier: 2,000 queries/month
- Check usage in dashboard

## Next Steps

1. Watch your traders make their first trades
2. Explore the Jupyter labs to understand the code
3. Customize trader strategies in `reset.py`
4. Add your own MCP servers
5. Experiment with different configurations

## Getting Help

If you encounter issues:

1. Check this troubleshooting guide
2. Review the Jupyter lab notebooks
3. Check OpenAI Agents SDK docs: https://github.com/openai/openai-agents-sdk
4. Check MCP documentation: https://modelcontextprotocol.io/
5. Open an issue on GitHub

## Security Best Practices

1. Never commit `.env` file to version control
2. Rotate API keys regularly
3. Set spending limits on API accounts
4. Monitor usage daily initially
5. Use read-only API keys where possible
6. Keep dependencies updated

---

Congratulations! You're ready to watch autonomous AI agents trade. Remember: this is for educational purposes only - do not use for actual trading decisions.
