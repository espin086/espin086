# JJ Espinoza

**ML/AI engineer and economist with 10+ years of experience.** I build LLM applications, ML platforms and the cloud infrastructure that runs them in production.

| | |
|---|---|
| **Focus** | LLM applications and agents, model evaluation, MLOps, applied econometrics |
| **Cloud** | AWS, GCP, Azure |
| **Core stack** | Python, SQL, FastAPI, Docker, Kubernetes, Terraform, GitHub Actions |
| **Open source** | [GPT-Jobhunter](https://github.com/espin086/GPT-Jobhunter): 97 stars, 21 forks |

## Featured projects

Applications I run and use, most useful first.

### [GPT-Jobhunter](https://github.com/espin086/GPT-Jobhunter)
An AI job-search app. It scores every job posting from 0 to 100% against a resume, checks the resume against applicant tracking systems, and lists the skills and keywords target jobs ask for that the resume lacks, so you know which skills to build next and how to format it.
- **Skills shown:** end-to-end ML product, embeddings and semantic search, API and UI built as separate services
- **Tech:** Python, OpenAI embeddings, FastAPI, Streamlit, SQLite, Docker, GitHub Actions

### [refinery](https://github.com/espin086/refinery)
A pipeline that turns business text into licensed training data for open-source language models. It removes personal information, pre-labels every record with a model and has people verify a slice, then publishes versioned JSONL datasets with lineage. It can fine-tune a Gemma model on a dataset and tear the training infrastructure down afterwards. It runs serverless on AWS with Terraform. Proof of concept: the code is complete but has not yet been run in a real AWS account.
- **Skills shown:** PII detection and scrubbing, LLM fine-tuning and evaluation, data labeling workflows, serverless AWS architecture, infrastructure as code, spec-driven development
- **Tech:** Python, AWS (Lambda, Step Functions, SageMaker, Comprehend, Bedrock), Terraform, Gemma, Typer, pytest, GitHub Actions, OpenSpec

### [propertybot](https://github.com/espin086/propertybot) [![CI](https://github.com/espin086/propertybot/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/propertybot/actions/workflows/ci.yml)
A real estate investment analyzer that has been used to find, buy and renovate real estate properties. It estimates what a listed home costs to repair from its size and condition, then computes the return of buying it with cash, with a loan, as a BRRRR deal or as a flip.
- **Skills shown:** computer vision on listing photos, financial modeling, AWS data pipelines, one tested core exposed as a CLI, an HTTP API, an MCP server and a terminal UI
- **Tech:** Python, uv, FastAPI, MCP SDK, Typer, Textual, Docker, OpenTelemetry, GitHub Actions, OpenSpec

### [sobres](https://github.com/AI-Solutions-Lab-LLC/sobres) [![CI](https://github.com/AI-Solutions-Lab-LLC/sobres/actions/workflows/ci.yml/badge.svg)](https://github.com/AI-Solutions-Lab-LLC/sobres/actions/workflows/ci.yml)
A command-line tool for equity analysis. It pulls market data, optimizes and backtests portfolios, separates alpha from factor exposure, forecasts prices and volatility, and plans goals such as retirement, with a web UI on the same commands. For research and education, not investment advice.
- **Skills shown:** portfolio optimization (Markowitz, efficient frontier, walk-forward backtests), factor models (CAPM, Fama-French), time-series econometrics (VAR, GARCH), Monte Carlo goal planning, a CLI and web UI generated from one command registry
- **Tech:** Python, Typer, pandas, SciPy, cvxpy, statsmodels, SQLAlchemy, FastAPI, React, Docker, GitHub Actions, OpenSpec

### [EmoTrack](https://github.com/espin086/EmoTrack)
A real-time emotion analytics app. It reads your webcam, detects eight emotions with AWS Rekognition, and charts today against a weekly baseline and 12-month trends, with data export to JSON and CSV. It runs as one Streamlit app or as a FastAPI backend with a Streamlit frontend in Docker.
- **Skills shown:** computer vision on a live video stream, cloud AI APIs, API cost control through frame sampling and batched writes, dashboards, standalone and containerized deployment
- **Tech:** Python, AWS Rekognition, OpenCV, Streamlit, FastAPI, SQLite, Docker, GitHub Actions

## Templates and supporting tools

Tools, templates and research that support the applications above.

### [AutoLearn](https://github.com/espin086/AutoLearn)
An automated machine learning app. Upload a CSV and it profiles the data, trains and ranks regression, classification or clustering models on a leaderboard, and saves the best one for download and predictions.
- **Skills shown:** automated ML, exploratory data analysis, model selection and inference, UI and backend built as separate modules
- **Tech:** Python, PyCaret, YData Profiling, Streamlit, pandas, uv, pytest

### [econometrics](https://github.com/espin086/econometrics) [![CI](https://github.com/espin086/econometrics/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/econometrics/actions/workflows/ci.yml)
An open-source econometrics tool for graduate research at Cal State Fullerton. It pulls FRED and IMF data and estimates structural VAR models of how foreign shocks move a small economy, with published reports on Nicaragua and Brazil.
- **Skills shown:** time-series econometrics, a tested Python package with an automated release pipeline, AI coding agents working under review gates
- **Tech:** Python CLI, FRED and IMF data, Docker, GitHub Actions (tests, CodeQL, release pipeline)

### [rodents](https://github.com/espin086/rodents) [![CI](https://github.com/espin086/rodents/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/rodents/actions/workflows/ci.yml)
A mouse jiggler with a terminal UI. It moves the pointer and switches browser tabs at random, human-looking intervals during working hours, and you set, start and stop it from one screen with a few keys.
- **Skills shown:** terminal UI design, a pure core with thin adapters enforced by tests, background threads tested against a fake desktop, spec-driven changes
- **Tech:** Python, Textual, Typer, PyAutoGUI, uv, GitHub Actions, OpenSpec

### [project-template](https://github.com/espin086/project-template) [![CI](https://github.com/espin086/project-template/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/project-template/actions/workflows/ci.yml)
The starting point for every project I build. One tested Python library is exposed three ways: a CLI, an HTTP API and an MCP server that AI agents can call. It ships with OpenTelemetry tracing, a Docker image, a `uv` tool install, a Homebrew formula, and CI that refuses a merge without tests, a linked issue and a written spec.
- **Skills shown:** software architecture (a pure core with thin adapters, enforced by tests), developer platforms and golden paths, MCP for AI agents, observability, CI/CD and supply-chain security
- **Tech:** Python, uv, FastAPI, MCP SDK, Typer, OpenTelemetry, Docker, GitHub Actions, pre-commit, Ruff, OpenSpec

### [jjutils](https://github.com/espin086/jjutils)
A Python package of data-wrangling helpers I reuse across my other projects. It reads and writes CSV, Excel, SQLite and BigQuery through classes with one consistent shape, and adds a DataFrame cleaner, data profiling, K-Means clustering with an elbow plot, and panel regression.
- **Skills shown:** reusable library design, data cleaning, storage backends behind a common interface, clustering and panel econometrics
- **Tech:** Python, pandas, SQLite, BigQuery, scikit-learn, statsmodels, linearmodels, openpyxl, GitHub Actions

### [my-development-environment](https://github.com/espin086/my-development-environment)
My macOS setup as code. One command installs the tools and links my zsh, tmux and iTerm2 configuration, so a new machine is ready to work on in minutes.
- **Skills shown:** shell scripting, idempotent setup automation, dotfile management
- **Tech:** Bash, Homebrew, Zsh and Oh My Zsh, tmux, iTerm2

**More:** [adk-and-mcp](https://github.com/espin086/adk-and-mcp) (AI agents on Google ADK and the Model Context Protocol) · [deepseek-ollama-fastapi](https://github.com/espin086/deepseek-ollama-fastapi) (streaming API for a local LLM) · [AIProtoCritic](https://github.com/espin086/AIProtoCritic) (LLM code review for Protobuf schemas)

## Skills

- **AI and ML:** LLM applications, AI agents, embeddings and retrieval, model evaluation, AI safety guardrails, scikit-learn, pandas
- **LLM platforms:** OpenAI, Claude and Gemini APIs, Google ADK, Model Context Protocol (MCP), LlamaGuard, Ollama
- **Backend:** Python, SQL, FastAPI, REST APIs, Streamlit, SQLite, BigQuery
- **Cloud and DevOps:** AWS (SageMaker, IAM), GCP (BigQuery), Docker, Kubernetes, Terraform, CI/CD with GitHub Actions
- **Quantitative:** econometrics (VAR and structural VAR), linear programming and optimization

## How I work

- **Spec before code.** A change starts as a written proposal, and each requirement gets a test.
- **One template for every project.** [project-template](https://github.com/espin086/project-template) puts these rules in code, so each new project starts with them.
- **AI agents under review.** I use Claude Code and Codex daily, behind the same tests, CI checks and review gates as my own code.
- **Models are tested like code.** A prompt or policy change is scored against a known-answer set before it ships.
