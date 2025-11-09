# 📈 Stock Picker Crew – Multi-Agent Investment Analysis

This project implements a **multi-agent stock research workflow** using the [crewAI](https://crewai.com) framework.  
Instead of depending on a single model, this system assigns multiple **specialized analyst agents** that gather data, evaluate companies, compare opportunities, and produce a clear, structured investment report.

Useful for:
- Stock screening and idea evaluation
- Long-term investment thesis development
- Sector and competitive analysis
- Portfolio decision support

---

## 🛠️ Installation

### Requirements
- Python **>= 3.10 and < 3.13**
- `uv` for environment + dependency management

Install `uv`:
```bash
pip install uv
```

Install project dependencies:
```bash
uv sync
```

---

## 🔑 Environment Variables

Copy `.env.example` → `.env` and add your API key(s):

```
OPENAI_API_KEY=your_openai_api_key_here
```

---

## 📂 Project Structure

```
stock_picker/
├── knowledge/                      # Preferences, notes, or stored insights
├── output/                         # Generated investment reports
│   └── report.md
└── src/stock_picker/
    ├── config/                     # Agent & task configuration
    ├── tools/                      # Custom utilities and data logic
    ├── crew.py                     # Builds the agent system
    └── main.py                     # Launches research
```

| File | Purpose |
|------|---------|
| `config/agents.yaml` | Defines agent roles, tone, expertise |
| `config/tasks.yaml`  | Defines research workflow steps |
| `crew.py`            | Assembles the full agent crew |
| `main.py`            | Entry point to start the analysis |

---

## ▶️ Running the System

From the project root:

```bash
crewai run
```

This will:
1. Assemble your research agents
2. Analyze the stock target(s)
3. Output a structured **report.md** inside `stock_picker/output/`

---

## 💡 Optional Enhancements

- Add real-time market data (Yahoo Finance, Polygon, Alpha Vantage, FRED, etc.)
- Create sector-specialist personas (Tech Analyst, Value Investor, Macro Strategist)
- Export results to Notion, Obsidian, Slack, PDF, Email, etc.

---

Build **smarter investment insights** with agent-based reasoning 📊🤖
