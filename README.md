# AI Log Analyzer

A practical DevOps + AI project showing how to analyze production-style logs with AI **without sending raw logs to the AI model**.

## Why this project exists

Many engineers paste raw production logs into AI tools during incidents.

That can be risky because logs may contain:

- emails
- IP addresses
- tokens
- internal hostnames
- request IDs
- customer identifiers

This project demonstrates a safer workflow:

```text
Raw Logs
   ↓
Sanitizer
   ↓
Pattern Extractor
   ↓
Token Estimator
   ↓
Local AI Investigator
   ↓
Human Validation
```

## Requirements

- Python 3.10+
- Optional: Ollama for local AI analysis

Install Ollama separately, then run:

```bash
ollama pull llama3.2
```

## Run the full demo

```bash
python generate_logs.py
python sanitizer.py
python pattern_extractor.py
python token_estimator.py
python ai_investigator.py
```

Or on Linux/macOS/Git Bash:

```bash
bash run_demo.sh
```
