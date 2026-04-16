# Financial Researcher

A CrewAI-powered agent crew that researches a company and produces a professional financial analysis report. Given a company name, it performs live web research and delivers a structured report with executive summary, analysis, and market outlook.

## How It Works

Two agents collaborate in sequence:

1. **Researcher** — Uses the Serper web search tool to gather current information about the company: status, performance, challenges, recent news, and future outlook.
2. **Analyst** — Takes the research output and writes a polished, professional report with executive summary, trend analysis, and market outlook.

The final report is saved to `output/analysis_report.md`.

## Project Structure

```
financial_researcher/
├── src/financial_researcher/
│   ├── config/
│   │   ├── agents.yaml       # Agent roles, goals, and backstories
│   │   └── tasks.yaml        # Task descriptions and expected outputs
│   ├── crew.py               # Crew definition and wiring
│   └── main.py               # Entry point
├── output/                   # Generated reports land here
├── .env                      # API keys and config (see setup)
├── .env.example              # Template for required env vars
└── pyproject.toml
```

## Setup

**1. Install dependencies**

```bash
uv sync
```

**2. Configure environment**

Copy `.env.example` to `.env` and fill in your keys:

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | Your OpenAI API key |
| `SERPER_API_KEY` | Your [Serper](https://serper.dev) API key (for web search) |
| `MODEL` | LLM to use (e.g. `openai/gpt-4o-mini`, `ollama/qwen3:latest`) |
| `COMPANY` | Company to research (e.g. `Apple Inc.`) |
| `MAX_ROUNDS` | Max agent iterations (default: `3`) |

## Usage

**Run the crew:**

```bash
crewai run
```

Or directly:

```bash
uv run financial_researcher
```

The report will be written to `output/analysis_report.md`.

**Other commands:**

```bash
# Test the crew over multiple iterations
crewai test -n 3 -m gpt-4o-mini

# Train the crew
crewai train -n 5 -f training.json

# Replay from a specific task
crewai replay -t <task_id>

# Reset crew memories
crewai reset-memories -a
```

## Output

The analyst produces a markdown report including:

- Executive summary
- Company background and current status
- Historical performance
- Key challenges and opportunities
- Recent news and events
- Market outlook (informational only — not financial advice)

## Requirements

- Python >= 3.10, < 3.14
- [uv](https://docs.astral.sh/uv/) package manager
- OpenAI API key
- Serper API key (free tier available at [serper.dev](https://serper.dev))
