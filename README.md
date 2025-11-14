# AI Workflow Observability

Distributed tracing and metrics for multi-agent AI workflows using OpenTelemetry.

## Features

- OpenTelemetry tracing across agent boundaries
- Spans for each LLM call including model, tokens, and latency
- Correlation IDs per workflow and tenant
- Metrics for p95/p99 latency, token usage, and success rates
- Jaeger and Grafana dashboards via docker-compose

## Tech Stack

- Python, FastAPI
- OpenTelemetry SDK + Collector
- Jaeger, Prometheus, Grafana

## Getting Started

```bash
docker-compose up -d  # start Jaeger + Grafana
pip install -r requirements.txt
uvicorn src.services.api:app --reload
```
## Demo Scenario
- Trigger a sample workflow via API.
- Open Jaeger and view trace with all spans (agents + LLM calls).
- Show Grafana dashboards with latency and token metrics.

## Dashboards
See docs/dashboards.md for sample queries and panels.

### 📁 Structure
ai-workflow-observability/
├─ src/
│  ├─ instruments/
│  │  ├─ tracing.py
│  │  └─ metrics.py
│  ├─ agents/
│  │  └─ sample_agent.py
│  ├─ workflows/
│  │  └─ sample_workflow.py
│  ├─ services/
│  │  └─ api.py
│  └─ config/
│     └─ settings.py
├─ otel/
│  ├─ collector-config.yaml
├─ docs/
│  ├─ architecture.md
│  └─ dashboards.md
├─ docker-compose.yml   # Jaeger/Grafana/Prometheus
├─ README.md
└─ requirements.txt
