# Text-to-SQL-Agent-Insightly_Agent

# Insightly Lite

**Ask questions about your shop's data in plain English. Get real numbers and charts back.**

Insightly Lite is an AI data assistant for an online clothing shop. You type a question like *"What was our net revenue in 2023?"* or *"Show monthly net revenue for 2023 as a line chart"*. The AI agents write the SQL, run it on your data, and give you a short answer or an interactive chart.

Every number in an answer comes from the database. The AI does not guess.

---

## What is this project about?

Most shop owners have lots of data (orders, customers, products, stock, website events) but no easy way to ask questions about it. Writing SQL or building dashboards takes time and skill.

Insightly Lite fixes this. You chat with it like a person. Behind the scenes, a small team of AI agents:

1. Understands your question
2. Looks at the database tables
3. Writes and runs a safe SQL query
4. Replies with the answer or draws a chart

**Quick facts**

| | |
|---|---|
| Data size | 3.3 million rows in 7 tables |
| Agents | 3 agents + 1 router |
| Tools | 4 |
| Average cost | about **$0.0005** per question |
| Response time | about 5 seconds |
| Hallucination rate | 0% in our tests |

---

## Use cases

- **Get quick numbers.** "How many orders did we get last month?" "Which brand sells the most?"
- **See charts.** "Plot revenue by month" or "Compare sales by category as a bar chart, top 10."
- **Ask follow-up questions.** "Now compare that by product category." The app remembers what "that" means.
- **Check metric meanings.** Ask about a business metric like *net revenue* and the app uses the official definition from its built-in glossary.
- **Check stock.** Ask questions about inventory.
- **Stay safe.** The app can only **read** data. If you ask it to change or delete something, it says no.

---

## Cost: agents and LLMs

### Which LLM is used?

All agents use one model: **`claude-haiku-5-5`** (Anthropic Claude). It is small, fast and cheap.

You can also use OpenAI or Groq. To change the model, set `LLM_MODEL=` in your `.env` file. Prices for other models are in `app/config.py`.

| Price for `claude-haiku-5-5` | |
|---|---|
| Input | $0.10 per 1M tokens |
| Output | $0.50 per 1M tokens |

Our prompts are about 2,000 to 6,000 tokens, and answers are short. Most of the cost is input (the schema, the prompt and the chat history).

> The same answers on `gpt-5.4-mini` cost about **8x more**.

### What does each agent cost?

| Agent | What it does | Typical tokens | Average cost per question |
|---|---|---|---|
| **Router** | Picks the right agent | ~250 | tiny |
| **Analyst** | Answers number questions with SQL | ~2,085 in / 109 out | **$0.0005** |
| **Chart agent** | Draws charts and explains them | ~2,472 in / 192 out | **$0.0009** |
| **Assistant** | Greetings and small talk | ~359 in / 67 out | **$0.0001** |
| **Memory** | Summarises old turns (only after 6 turns) | ~600 | tiny |

Measured on our backtest (Nov 2026). The whole test run cost less than $0.01.

### Monthly cost example

If you ask **1,000 questions a day** and **25%** of them are charts:

- About **$0.60 per day**
- About **$18 per month**

### Why is it so cheap?

- A small, cheap model
- Short answers
- SQL does the math (the model does not add up numbers)
- Memory keeps the chat history small

The app shows the cost of every answer and the total cost of each chat. The API also returns `cost_usd` with every reply.

---

## Agent architecture

### The big picture

You talk to the web app. The web app talks to the API. The API runs the agents. The agents read the shop database and call the LLM.

```mermaid
flowchart LR
    You[You / Browser] --> UI[Streamlit app<br/>port 8501]
    UI -->|HTTP| API[FastAPI<br/>port 8000]
    API --> Agents[LangGraph agents]
    Agents --> LLM[Anthropic<br/>claude-haiku-5-5]
    Agents --> Shop[(shop.db<br/>read-only)]
    Agents --> Mem[(memory.db<br/>chats + summaries)]
    CSV[7 CSV files] -.->|load once| Shop
```

Two Docker containers run the project: the **API** and the **web app**.

### Agent workflow

The agents run as one **LangGraph** graph. The router sends each question to the right agent. The agent uses its tools in a loop until it can answer. Then memory saves the turn.

```mermaid
flowchart TD
    Q[Question] --> R{Router}
    R -->|data| A[Analyst agent]
    R -->|chart| C[Chart agent]
    R -->|chat| S[Assistant]
    A <--> T[Tools]
    C <--> T
    A --> M[Memory: save + summarise]
    C --> M
    S --> M
    M --> Ans[Answer]
```

### The agents

Each agent has one job, one prompt and a fixed set of tools.

| Agent | Job | Input | Output | Tools |
|---|---|---|---|---|
| **Router** | Decides who answers | Last 6 turns | `{"route": "data" \| "chart" \| "chat"}` | None |
| **Analyst** | Answers questions with real SQL | Question + last 6 turns + memory summary | A bold one-line answer + up to 2 short sentences | `get_schema`, `lookup_metric`, `run_sql` |
| **Chart agent** | Draws the right chart and explains it | Question + last 6 turns + memory summary | A Plotly chart + 2 to 3 insight bullets | `get_schema`, `lookup_metric`, `run_sql`, `make_chart` |
| **Assistant** | Greetings, "what can you do?", "remind me" questions | Question + last 6 turns + memory summary | A short, friendly reply | None (never touches the database) |
| **Memory** | Keeps long chats small | Old turns + old summary | New summary (up to 8 bullets) | None |

### The tools

The agent reads each tool's description to decide when to use it. If a tool returns an error, the agent can fix its own SQL and try again.

| Tool | What it does | Safety rule |
|---|---|---|
| `get_schema` | Shows all tables and columns | Read-only |
| `lookup_metric` | Finds the official definition of a business metric (this is the RAG step) | Fixed glossary of 8 metrics |
| `run_sql` | Runs one SQLite `SELECT` and returns up to 50 rows | `SELECT` only, read-only connection, 60 second limit |
| `make_chart` | Runs a `SELECT` and builds a Plotly chart | Same as `run_sql`, up to 500 rows |

### Memory

There are two layers:

1. **Everything, on disk.** Every message, tool call and chart is saved in `memory.db` for each chat. Chats survive restarts and can be reopened from the sidebar.
2. **What the model sees.** The model sees the last **6 turns** word for word, plus a **short summary** of everything older. This keeps the prompt small and the cost low.

### Safety (guardrails)

- Only `SELECT` queries are allowed
- The database is opened in read-only mode
- Every query stops after 60 seconds
- If there is no data for a period, the agent says so. It does not report it as 0.
- Chart insights may only quote numbers that appear in the chart summary

### What happens when you ask a question

1. You ask in the web app (`ui/app.py`)
2. The API starts the agent graph (`app/main.py`)
3. The router picks an agent (`app/graph.py`)
4. The agent uses its tools (`app/tools.py`, `app/knowledge.py`, `app/charts.py`)
5. Guardrails check every query (`app/data.py`)
6. Memory saves the turn (`data/memory.db`)
7. You see the answer, the chart, the cost and the steps behind it

---

## Folder structure

```
insightly-lite/
├─ app/                 Backend: API, agents, tools
│  ├─ config.py         Settings, model prices, cost helper
│  ├─ data.py           Loads CSVs into SQLite; safe read-only queries
│  ├─ knowledge.py      Metric definitions (the RAG retriever)
│  ├─ tools.py          The 4 tools
│  ├─ charts.py         Builds Plotly charts
│  ├─ llm.py            Connects to Claude (or OpenAI / Groq)
│  ├─ graph.py          Router, agents, tool loop, memory
│  └─ main.py           FastAPI endpoints
├─ ui/app.py            Streamlit web app
├─ tests/backtest.py    Backtest 1: 29 checks, no API cost
├─ evals/               Backtest 2: agent quality
├─ docs/                Architecture and agent pages
├─ data files/          Your 7 CSV files (read-only, git-ignored)
├─ data/                shop.db and memory.db (created by the app)
├─ Dockerfile
├─ docker-compose.yml
├─ requirements.txt
└─ .env                 Your API key (never committed)
```

---

## Tech stack

FastAPI · LangGraph · Streamlit · Plotly · SQLite · Docker · Anthropic Claude

---

## How to run it

You need **Docker Desktop** and an **Anthropic API key** (an OpenAI or Groq key also works).

**1. Add your key**

```bash
cp .env.example .env
```

Open `.env` and paste your key after `ANTHROPIC_API_KEY=`.
(On Windows PowerShell, use `copy .env.example .env`.)

**2. Add your data**

Put your 7 CSV files in the `data files/` folder.

**3. Start**

```bash
docker compose up --build
```

Then open **http://localhost:8501**.

The first start loads the data and takes a few minutes. After that it starts in seconds.

**Ports busy?**

```bash
API_PORT=8100 UI_PORT=8601 docker compose up
```

(On Windows PowerShell: `$env:API_PORT=8100; $env:UI_PORT=8601; docker compose up`)

**New data?** Update the CSV files (same file names), delete `data/shop.db`, and start again.

---

## Testing

Run these in a second terminal while the app is running.

| Test | What it checks | Cost | Command |
|---|---|---|---|
| Backtest 1 | 29 checks: data, tools, charts, blocked writes, memory | Free | `docker compose exec api python tests/backtest.py` |
| Backtest 2 | Real tasks scored on 10 quality metrics | about 3 cents | `docker compose exec api python -m evals.run` |

**Latest quality results** (`claude-haiku-5-5`)

| Metric | Score |
|---|---|
| Task completion | 100% |
| Success rate | 100% |
| Tool call accuracy | 100% |
| Groundedness | 100% |
| Hallucination rate (lower is better) | 0% |
| Human intervention rate (lower is better) | 0% |
| Planning accuracy | 96% |
| Trajectory accuracy | 94% |
| Latency (median / p95) | 3.0 s / 5.7 s |
| Cost per task | $0.0005 |