# Quick Start Guide

Get the Autonomous Trading Floor running in 5 minutes!

## Prerequisites

- Python 3.11+
- Node.js 18+
- OpenAI API key
- Polygon.io API key (free tier)
- Brave Search API key (free tier)

## Installation

### 1. Install uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Install Dependencies

```bash
uv sync
```

Or with pip:
```bash
pip install -r requirements.txt
```

### 3. Install Node Dependencies

```bash
npx playwright install
```

### 4. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` and add your API keys:
```env
OPENAI_API_KEY=your_key_here
POLYGON_API_KEY=your_key_here
BRAVE_API_KEY=your_key_here
```

### 5. Initialize Traders

```bash
uv run reset.py
```

## Run the System

**Terminal 1** - Start Dashboard:
```bash
uv run app.py
```

**Terminal 2** - Start Trading Floor:
```bash
uv run trading_floor.py
```

Open your browser to `http://localhost:7860` and watch the magic happen!

## What You'll See

- 4 traders: Warren, George, Ray, Cathie
- Each starts with $10,000
- Real-time portfolio tracking
- Live trading decisions
- Agent activity logs

## Stopping

Press `Ctrl+C` in both terminals

## Next Steps

- Read [SETUP.md](SETUP.md) for detailed instructions
- Read [ARCHITECTURE.md](ARCHITECTURE.md) to understand how it works
- Customize strategies in `reset.py`
- Adjust trading frequency in `.env` (`RUN_EVERY_N_MINUTES`)

## Troubleshooting

**Windows Users**: Use WSL (see SETUP.md)

**Rate Limiting**: Increase `RUN_EVERY_N_MINUTES` in `.env`

**Errors**: Check that all API keys are correct in `.env`

## Getting API Keys

- **OpenAI**: https://platform.openai.com/api-keys
- **Polygon.io**: https://polygon.io (free tier)
- **Brave Search**: https://brave.com/search/api/ (free tier)

---

For detailed documentation, see:
- [README.md](README.md) - Full project overview
- [SETUP.md](SETUP.md) - Detailed setup guide
- [ARCHITECTURE.md](ARCHITECTURE.md) - Technical documentation
