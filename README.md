MLPrep AI

AI-Powered Data Analyst & ML Preparation Suite

Chat with your data. Generate insights. Visualize results. Prepare datasets for ML — without writing code.

Live Demo · Backend · MIT License

Author: Kartikeya Shukla · kartikeya@splixon.com

</div>

Overview

MLPrep AI is a full-stack AI data analysis platform built with a multi-agent LangGraph backend and React frontend.

Upload CSV, Excel, or JSON datasets and interact with them using natural language. MLPrep AI can analyze data, generate charts, identify data-quality issues, assess ML readiness, clean datasets, and turn results into actionable insights.

Key Features

🤖 Multi-Agent AI Pipeline — LangGraph-powered specialist agents for analysis, profiling, quality checks, ML readiness, visualization, and insights.

🧠 AI Copilot — Ask questions about datasets using natural language with persistent multi-turn memory.

📊 AI Visualization — Automatically generates interactive Vega-Lite charts.

🛡️ Data Quality Checks — Detects missing values, duplicates, outliers, imbalance, and high-cardinality columns.

🤖 ML Readiness Scoring — Scores features from 0–100 and recommends preprocessing steps.

🧹 AI Data Cleaning — Generates and executes step-by-step cleaning plans.

📖 Data Stories — Converts dataset statistics into structured narratives and recommendations.

🗂️ Dataset Registry — Upload, import, manage, activate, and switch between datasets.

🔍 Observability — Tracks LLM calls, routing decisions, code execution, and errors.

Architecture

React + Vite Frontend
        │
        │ HTTPS + Firebase Auth
        ▼
FastAPI API Gateway
        │
        ▼
LangGraph Agent Orchestration
        │
        ├── Orchestrator
        ├── Analyst
        ├── Visualizer
        ├── Profiler
        ├── Quality
        ├── ML Readiness
        └── Insights
        │
        ├── Groq / Llama
        └── Google Gemini
        │
        ├── PostgreSQL / Firestore
        └── Parquet Dataset Storage

Agent Flow

The orchestrator classifies each request and routes it to the appropriate specialist:

Question
   │
   ▼
Orchestrator
   │
   ├── Analysis ─────────────► Analyst
   ├── Analysis + Chart ─────► Analyst → Visualizer
   ├── Insights ─────────────► Analyst → Insights
   ├── Profiling ────────────► Profiler
   ├── Quality / ML ─────────► Quality → ML Readiness
   └── Ambiguous ────────────► Clarification

The Analyst can generate and execute Pandas code and automatically retry failed executions with LLM-powered corrections.

Tech Stack

Backend

Python 3.11+

FastAPI

LangGraph + LangChain

Pandas, NumPy, PyArrow

Groq / Llama

Google Gemini

PostgreSQL / Firestore

Firebase Admin SDK

Docker

Sentry

Frontend

React 18

Vite

Firebase Auth

Vega-Lite / React Vega

Axios

Custom CSS

Infrastructure

Vercel — Frontend

Render — Backend

Firebase — Authentication & Firestore

PostgreSQL — Persistent state

GitHub — Source control & CI/CD

Core Modules

Module

Purpose

AI Copilot

Natural-language dataset analysis

AI Visualizer

Interactive chart generation

Data Profiler

Dataset statistics and structure

Quality Check

Data-quality auditing

ML Readiness

ML suitability scoring

AI Cleaner

Automated dataset cleaning

AI Insights

Business-focused interpretation

Data Story

Narrative reports

Dataset Registry

Dataset management

Trace Viewer

Execution and LLM observability

Getting Started

Requirements

Python 3.11+

Node.js 18+

Groq and/or Google API key

Backend

cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# Add your API keys

uvicorn main:app --reload --port 8000

Frontend

cd frontend
npm install

cp .env.example .env.local
# Configure Firebase and backend URL

npm run dev

Docker

docker-compose up --build

API Highlights

Method

Endpoint

Purpose

POST

/api/chat

Run AI data analysis

POST

/api/chat/copilot

Persistent AI Copilot

POST

/api/upload

Upload datasets

POST

/api/import

Import from Kaggle / URL

GET

/api/datasets

List datasets

POST

/api/insights

Generate insights

POST

/api/visualization

Generate charts

POST

/api/explanation

Explain data/concepts

POST

/api/story

Generate data story

POST

/api/cleaning/{session_id}/plan

Create cleaning plan

POST

/api/cleaning/{session_id}/execute

Execute cleaning

GET

/api/traces/{session_id}

View execution traces

Security

Firebase ID-token authentication

Restricted Pandas execution sandbox

Explicit CORS allowlist

File type and size validation

Per-session dataset isolation

Credential redaction in Sentry

Roadmap

Streaming responses

SQL / MySQL / BigQuery support

Collaborative analysis sessions

Scheduled reports

OpenAI / Anthropic / Ollama model support

Jupyter notebook export

Data lineage tracking

Author

Kartikeya Shukla

AI / ML Builder · Full-Stack Engineer

LinkedIn · kartikeya@splixon.com

Built with ❤️ using LangGraph, FastAPI, React, and a focus on practical AI-powered data workflows.

<div align="center">

⭐ Star the repository if you find MLPrep AI useful.
[Live Demo](https://mlprep-ai.vercel.app) · [Report Bug](https://github.com/07pavan/MLprep_ai/issues) · [Request Feature](https://github.com/07pavan/MLprep_ai/issues)

</div>
