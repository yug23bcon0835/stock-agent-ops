# Codebase Structure Guide: MLOps Stock Prediction Pipeline

Welcome to the MLOps Stock Prediction Pipeline codebase. This project implements a production-ready system for stock price prediction using LSTM models, Transfer Learning, AI Agents, and a robust MLOps stack.

## 🏗️ Project Overview

The system uses a **Parent-Child Transfer Learning Strategy**:
1.  **Parent Model**: Trained on broad market data (S&P 500 - `^GSPC`).
2.  **Child Model**: Specific stock models (e.g., `AAPL`, `NVDA`) that leverage the weights of the parent model for faster and more accurate specialized training.

---

## 📂 Directory Structure & Connections

### 1. `backend/` - The Brain (FastAPI)
- **`api.py`**: Defines all REST endpoints. It acts as the orchestrator, calling services from `src/`.
- **`tasks.py`**: Handles background execution of long-running training jobs.
- **`main.py`**: Entry point for the FastAPI server, initializes connections to Redis and MLflow.
- **`state.py`**: Manages global application state (Redis client, Prometheus metrics).

### 2. `src/` - Core Logic & ML Engine
This is where the heavy lifting happens.
- **`pipelines/`**: Orchestrates the flow.
    - `training_pipeline.py`: Logic for training parent and child models.
    - `inference_pipeline.py`: Logic for generating predictions.
- **`model/`**: Model architecture (`definition.py`), training loops (`training.py`), and evaluation logic (`evaluation.py`).
- **`agents/`**: AI Agent logic using LangGraph.
    - `graph.py`: Defines the agent's workflow/state machine.
    - `tools.py`: Tools the agent uses (e.g., fetching news, technical analysis).
- **`data/`**: Data ingestion and preprocessing utilities.
- **`monitoring/`**: Drift detection (`drift.py`) and agent evaluation (`agent_eval.py`).
- **`memory/`**: Semantic cache implementation using Qdrant.

### 3. `feature_store/` - Data Foundation
- Uses **Feast** to manage ML features.
- `features.py`: Defines the feature views and entities for stock data.
- Ensures consistency between training and serving data.

### 4. Frontend Applications
- **`frontend/`**: The main user interface (Streamlit) for interacting with the AI Financial Analyst.
- **`monitoring_app/`**: A dedicated dashboard (Streamlit) for system health, drift reports, and model performance.

### 5. Infrastructure & Observability
- **`prometheus/` & `grafana/`**: Real-time metrics and visualization.
- **`mlruns/`**: Local storage for MLflow experiment tracking.
- **`k8s/`**: Kubernetes manifests for deployment.
- **`docker-compose.yml`**: Orchestrates the entire stack (FastAPI, Redis, Qdrant, Prometheus, Grafana, MLflow) locally.

---

## 🔄 How Folders Are Connected (The Data Flow)

1.  **User Request**: User enters a ticker in the `frontend`.
2.  **API Call**: Frontend calls `backend/api.py` (`POST /analyze`).
3.  **Agent Activation**: `backend/api.py` calls `src/agents/graph.py`.
4.  **Model Check**: The agent/pipeline checks if a trained child model exists for the ticker.
5.  **Auto-Training (if needed)**:
    - If missing, `backend/tasks.py` triggers `src/pipelines/training_pipeline.py`.
    - `training_pipeline.py` uses features from `feature_store/`.
    - It saves the model to `outputs/` and logs to `mlruns/`.
6.  **Inference**: `src/pipelines/inference_pipeline.py` runs predictions.
7.  **Monitoring**: `monitoring_app/` queries `backend/api.py` which uses `src/monitoring/` to report on model health.

---

## 🚀 How to Start Studying the Codebase

### Step 1: High-Level Entry Points
- Read **`backend/api.py`** to see all available features from a consumer's perspective.
- Run the system using `./run_docker.sh` and explore the `/docs` (Swagger) endpoint.

### Step 2: The ML Core
- Explore **`src/model/definition.py`** to understand the LSTM architecture.
- Study **`src/pipelines/training_pipeline.py`** to see how Transfer Learning is implemented (how the child model loads parent weights).

### Step 3: Data Management
- Look at **`feature_store/features.py`** to see what data is being used for training.
- Check **`src/data/`** to see how raw data is transformed.

### Step 4: AI Agent & Graph
- Dive into **`src/agents/graph.py`** and **`nodes.py`** to understand how the multi-agent system researches a stock.

---

## 🛠️ Next Action Steps

1.  **Local Setup**: Run `docker-compose up` to see all services running together.
2.  **Train Parent**: Trigger the parent training via the Monitoring App or `POST /train-parent`. This is required before any child models can be trained.
3.  **Run Analysis**: Use the main frontend to analyze a ticker (e.g., `AAPL`). Watch the logs to see the auto-training and agent execution in real-time.
4.  **Inspect Metrics**: Visit the Grafana dashboard (port 3000) to see system and model metrics.
