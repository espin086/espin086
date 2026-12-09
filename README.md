<p align="center">
  <img src="docs/assets/banner.svg" alt="JJ Espinoza: ML/AI engineer and economist who builds AI products people use" width="100%">
</p>

**ML/AI engineer and economist with 10+ years of experience.** I build LLM applications, ML platforms and the cloud infrastructure that runs them in production.

| | |
|---|---|
| **Focus** | LLM applications and agents, model evaluation, MLOps, applied econometrics |
| **Cloud** | AWS, GCP, Azure |
| **Core stack** | Python, SQL, FastAPI, Docker, Kubernetes, Terraform, GitHub Actions |
| **Open source** | [GPT-Jobhunter](https://github.com/espin086/GPT-Jobhunter): 97 stars, 21 forks |

## Featured projects

Applications I run and use, most useful first. Each card shows what kind of product it is, its status (green: in use, indigo: in development), how it runs, live CI, and what it is built with.

### [refinery](https://github.com/espin086/refinery)

![type](https://img.shields.io/badge/type-AI_data_pipeline-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_development-8B9BFF?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-CLI_%C2%B7_AWS_serverless-8B9BFF?labelColor=0f172a) [![CI](https://github.com/espin086/refinery/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/refinery/actions/workflows/ci.yml)

Turns the business text a company has the right to license into privacy-cleaned, labeled training data for language models, with a record of where every record came from and what it may be used for. Its cleaning step reached 0.930 precision and 0.843 recall on 3,546 labeled records in a real AWS account.

- **Skills shown:** PII detection and scrubbing, LLM fine-tuning and evaluation, data labeling workflows, serverless AWS architecture, infrastructure as code, spec-driven development

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white) ![Gemma](https://img.shields.io/badge/Gemma-4285F4?logo=google&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

### [GPT-Jobhunter](https://github.com/espin086/GPT-Jobhunter)

![type](https://img.shields.io/badge/type-AI_job_matching-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_use-34d399?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-web_app_%C2%B7_REST_API-8B9BFF?labelColor=0f172a) [![CI](https://github.com/espin086/GPT-Jobhunter/actions/workflows/python_application.yml/badge.svg)](https://github.com/espin086/GPT-Jobhunter/actions/workflows/python_application.yml)

Upload a resume and every job posting is ranked from 0 to 100% by how well it fits, with an applicant tracking system score, a resume rewrite aimed at the best matches and a board to track applications.

- **Skills shown:** end-to-end ML product, embeddings and semantic search, API and UI built as separate services

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

### [propertybot](https://github.com/espin086/propertybot)

![type](https://img.shields.io/badge/type-Real_estate_analysis-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_development-8B9BFF?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-CLI_%C2%B7_API_%C2%B7_MCP_%C2%B7_TUI-8B9BFF?labelColor=0f172a) [![CI](https://github.com/espin086/propertybot/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/propertybot/actions/workflows/ci.yml)

Tells a rental investor what a listed home will cost to repair and what it returns as a cash purchase, a loan, a BRRRR deal or a flip. The original product was used to find, buy and renovate real properties; this is its tested rebuild.

- **Skills shown:** computer vision on listing photos, financial modeling, AWS data pipelines, one tested core exposed as a CLI, an HTTP API, an MCP server and a terminal UI

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?logo=modelcontextprotocol&logoColor=white) ![Typer](https://img.shields.io/badge/Typer-000000?logo=typer&logoColor=white) ![Textual](https://img.shields.io/badge/Textual-3F4FD9) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?logo=opentelemetry&logoColor=white)

### [sobres](https://github.com/AI-Solutions-Lab-LLC/sobres)

![type](https://img.shields.io/badge/type-Investment_research-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_use-34d399?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-CLI_%C2%B7_web_UI_%C2%B7_API-8B9BFF?labelColor=0f172a) [![CI](https://github.com/AI-Solutions-Lab-LLC/sobres/actions/workflows/ci.yml/badge.svg)](https://github.com/AI-Solutions-Lab-LLC/sobres/actions/workflows/ci.yml)

Lets individual investors test a portfolio, a strategy or a retirement plan on real market data and check whether the result holds up out of sample, from one command line or a local web UI. For research and education, not investment advice.

- **Skills shown:** portfolio optimization (Markowitz, efficient frontier, walk-forward backtests), factor models (CAPM, Fama-French), time-series econometrics (VAR, GARCH), Monte Carlo goal planning, a CLI and web UI generated from one command registry

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Typer](https://img.shields.io/badge/Typer-000000?logo=typer&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)

### [EmoTrack](https://github.com/espin086/EmoTrack)

![type](https://img.shields.io/badge/type-Expression_analytics-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_development-8B9BFF?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-web_app_%C2%B7_API-8B9BFF?labelColor=0f172a) [![CI](https://github.com/espin086/EmoTrack/actions/workflows/python_application.yml/badge.svg)](https://github.com/espin086/EmoTrack/actions/workflows/python_application.yml)

Shows which facial expressions your camera picks up and how they shift across days and weeks, with a live session view, period comparisons and export, and every record kept on your own computer.

- **Skills shown:** computer vision on a live video stream, cloud AI APIs, API cost control through frame sampling and batched writes, dashboards, standalone and containerized deployment

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![AWS Rekognition](https://img.shields.io/badge/AWS_Rekognition-232F3E?logo=amazonwebservices&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

## Templates and supporting tools

Tools, templates and research that support the applications above.

### [AutoLearn](https://github.com/espin086/AutoLearn)

![type](https://img.shields.io/badge/type-Automated_ML-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_use-34d399?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-web_app-8B9BFF?labelColor=0f172a)

Upload a CSV file and get a data quality report and a ranked leaderboard of regression, classification or clustering models, then download the best one or score new data, all in the browser with no code.

- **Skills shown:** automated ML, exploratory data analysis, model selection and inference, UI and backend built as separate modules

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![PyCaret](https://img.shields.io/badge/PyCaret-1F2937) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white)

### [econometrics](https://github.com/espin086/econometrics)

![type](https://img.shields.io/badge/type-Econometrics_toolkit-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_use-34d399?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-CLI_%C2%B7_library-8B9BFF?labelColor=0f172a) [![CI](https://github.com/espin086/econometrics/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/econometrics/actions/workflows/ci.yml)

Helps economists show which foreign variables a small economy can be treated as independent of, then measure how foreign shocks move its output and prices, with every result rebuildable from code. Used for the Nicaragua and Brazil reports.

- **Skills shown:** time-series econometrics, a tested Python package with an automated release pipeline, AI coding agents working under review gates

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-4051B5) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white) ![Typer](https://img.shields.io/badge/Typer-000000?logo=typer&logoColor=white)

### [rodents](https://github.com/espin086/rodents)

![type](https://img.shields.io/badge/type-Desktop_utility-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_use-34d399?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-TUI_%C2%B7_CLI-8B9BFF?labelColor=0f172a) [![CI](https://github.com/espin086/rodents/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/rodents/actions/workflows/ci.yml)

Keeps your computer awake and showing as active while you are away, with human-looking mouse moves and browser tab switches inside the working hours you set, started and stopped from one terminal screen.

- **Skills shown:** terminal UI design, a pure core with thin adapters enforced by tests, background threads tested against a fake desktop, spec-driven changes

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Textual](https://img.shields.io/badge/Textual-3F4FD9) ![Typer](https://img.shields.io/badge/Typer-000000?logo=typer&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white) ![OpenSpec](https://img.shields.io/badge/OpenSpec-444444)

### [project-template](https://github.com/espin086/project-template)

![type](https://img.shields.io/badge/type-Project_template-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_use-34d399?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-CLI_%C2%B7_API_%C2%B7_MCP_%C2%B7_TUI-8B9BFF?labelColor=0f172a) [![CI](https://github.com/espin086/project-template/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/project-template/actions/workflows/ci.yml)

Starts a new Python project with the plumbing a production service needs already built and tested: four interfaces over one library, CI, releases, tracing, AI agent guardrails and the README standard every project here follows.

- **Skills shown:** software architecture (a pure core with thin adapters, enforced by tests), developer platforms and golden paths, MCP for AI agents, observability, CI/CD and supply-chain security

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?logo=modelcontextprotocol&logoColor=white) ![Textual](https://img.shields.io/badge/Textual-3F4FD9) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?logo=opentelemetry&logoColor=white)

### [jjutils](https://github.com/espin086/jjutils)

![type](https://img.shields.io/badge/type-Data_library-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_use-34d399?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-library-8B9BFF?labelColor=0f172a)

Gives analysts one consistent set of small Python classes to load, clean, profile and cluster tabular data from CSV, Excel, SQLite and BigQuery, so the same steps stop being rewritten in every project.

- **Skills shown:** reusable library design, data cleaning, storage backends behind a common interface, clustering and panel econometrics

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-4051B5) ![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)

### [my-development-environment](https://github.com/espin086/my-development-environment)

![type](https://img.shields.io/badge/type-Mac_dev_setup-38bdf8?labelColor=0f172a) ![status](https://img.shields.io/badge/status-in_use-34d399?labelColor=0f172a) ![runs as](https://img.shields.io/badge/runs_as-CLI_%C2%B7_TUI-8B9BFF?labelColor=0f172a) [![CI](https://github.com/espin086/my-development-environment/actions/workflows/ci.yml/badge.svg)](https://github.com/espin086/my-development-environment/actions/workflows/ci.yml)

Turns a fresh Mac into a working development machine with one command, and shows at any time what is installed, what is missing and the fix for each gap.

- **Skills shown:** shell scripting, idempotent setup automation, dotfile management

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Homebrew](https://img.shields.io/badge/Homebrew-FBB040?logo=homebrew&logoColor=black) ![tmux](https://img.shields.io/badge/tmux-1BB91F?logo=tmux&logoColor=white) ![Textual](https://img.shields.io/badge/Textual-3F4FD9) ![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white)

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
