# QueryPilot AI

**Ask your data questions in plain English. QueryPilot AI generates SQL and asks for clarification when your request could mean more than one thing.**

QueryPilot AI is a Text-to-SQL project built with Python, FastAPI, PostgreSQL, and configurable LLM providers. It uses a sample retail analytics warehouse for development and demonstration.

## Features

- Natural-language questions translated into SQL
- Follow-up questions for ambiguous requests
- Plain-English answers with the generated SQL and assumptions
- Gemini, Groq, and local Ollama provider options
- PostgreSQL sample data and warehouse setup
- Command-line and REST API entry points
- SQL validation and bounded repair attempts

## Example

```text
You: Who was our best customer last month?
QueryPilot AI: Should I rank customers by revenue, net revenue, order count, or average order value?
You: Revenue
QueryPilot AI: [answer, SQL, and assumptions]
```

## Requirements

- Python 3.11 or newer
- Docker Desktop with Docker Compose
- One LLM provider: Gemini, Groq, or Ollama

## Setup on Windows

Open PowerShell in the repository folder.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
Copy-Item .env.example .env
notepad .env
```

Set the database passwords and select a provider in `.env`. For Gemini, add `GEMINI_API_KEY`. For Groq, add `GROQ_API_KEY`. For Ollama, install Ollama and download the configured model, for example `ollama pull qwen3:8b`.

Start the database and load the sample dataset.

```powershell
docker compose up -d
.\.venv\Scripts\python.exe -m db.seed
```

## Run the command-line app

```powershell
.\.venv\Scripts\python.exe -m app.cli "How many active customers do we have?"
.\.venv\Scripts\python.exe -m app.cli "Who was our best customer last month?"
```

The second example may ask a follow-up question so the metric is clear.

## Run the API

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.api:app --reload
```

Open the interactive API documentation at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

The API exposes session creation, question submission, and clarification endpoints. Session state is kept in memory and is lost when the service restarts.

## Run tests

```powershell
.\.venv\Scripts\python.exe -m pytest
```

Some integration and live-provider tests need a running PostgreSQL database or configured LLM access. Check the test output for skipped tests.

## Repository layout

```text
app/        API, CLI, question pipeline, clarification, SQL generation and validation
config/     warehouse schema documentation and business glossary
db/         PostgreSQL schemas, warehouse setup and sample data seeding
eval/       evaluation cases and runners
prompts/    prompt templates
tests/     automated tests
```

## Current status and limitations

The API and CLI are available. A complete chat web interface is not included yet. Model output quality, response time, and clarification accuracy depend on the selected provider and model. Evaluation results and known gaps are documented in `progress.md` and the project reports.

## Configuration notes

- `.env` contains local credentials and API keys. Keep it private and do not commit it.
- `.env.example` is the safe configuration template to share.
- `.venv` is a local Python environment and should not be committed.
- The sample dataset is synthetic and intended for development and demonstration.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

