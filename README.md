# Multi-Agent System Using LangGraph MCP Supervisor Guardrails HITL
A production-pattern multi-agent travel planning assistant built with LangGraph and MCP — featuring a Supervisor agent for workflow coordination, input Guardrails for request validation, Human-In-The-Loop approval flows, and a custom MCP server for weather data — all served through a FastAPI web interface.

---

## What This Project Does

Most AI assistants generate plans and immediately return them — no review, no safety checks, no human approval. This system goes further by implementing **safe, reviewable AI workflows** where every travel plan passes through guardrails before being drafted, requires human approval before being confirmed, and can be revised based on feedback.

```
User sends travel planning prompt
        ↓
Input Guardrails — validate and sanitize the request
        ↓
Supervisor Agent — coordinates the planning workflow
        ↓
Travel Planner Agent — drafts the itinerary
        ├── MCP Server — real-time weather data
        └── Tool calls — flights, hotels, activities
        ↓
Plan returned as DRAFT — not confirmed yet
        ↓
Human-In-The-Loop (HITL)
        ├── Approved → plan confirmed and returned
        └── Rejected → feedback sent back to planner → revised
        ↓
Final approved travel plan
```

---

## Demo

**POST /api/travel**
```json
{
  "message": "Plan a 5-day trip to Paris in March for 2 people",
  "thread_id": "user-session-123"
}
```

**Response — draft plan returned, awaiting approval:**
```json
{
  "status": "pending_approval",
  "thread_id": "user-session-123",
  "draft": "Day 1: Arrive CDG, check into hotel near Marais...",
  "message": "Plan ready for your review"
}
```

**POST /api/travel/approve**
```json
{
  "thread_id": "user-session-123",
  "approved": false,
  "feedback": "Add more museum visits and remove the Seine cruise"
}
```

Agent revises the plan based on feedback and returns a new draft for approval.

---

## Architecture

```
User Browser
      ↓
FastAPI Web App (app.py)
      ↓
Backend Orchestration (backend.py)
      │
      ├── Input Guardrails
      │       └── Validate user request before any agent runs
      │
      ├── Supervisor Agent
      │       └── Coordinates agent workflow and routing decisions
      │
      ├── Travel Planner Agent
      │       ├── MCP Client (mcp_client.py)
      │       │       └── Connects to MCP server for tool calls
      │       └── Custom Weather MCP Server
      │               └── Real-time weather data for destinations
      │
      └── Human-In-The-Loop Checkpoint
              ├── Plan returned as DRAFT
              ├── User approves → confirmed
              └── User rejects + feedback → agent revises → new draft
```

---

## Key Concepts

### Input Guardrails
Before any agent runs, the user's request is validated:
- Detects off-topic or unsafe prompts
- Ensures the request is a legitimate travel planning query
- Blocks requests that would produce harmful or irrelevant output

### Supervisor Agent
Coordinates the multi-agent workflow:
- Decides which sub-agents to invoke
- Manages task sequencing
- Routes output between planning and approval stages

### Human-In-The-Loop (HITL)
Plans are never auto-confirmed:
```
Draft Plan Generated
       ↓
HITL Checkpoint — LangGraph interrupts workflow
       ↓
User reviews plan at /api/travel/approve
       ├── approved: true  → workflow resumes → final plan
       └── approved: false → feedback injected → agent revises
```

### MCP (Model Context Protocol)
Custom MCP server provides domain-specific tools to the agents:
- Weather data for travel destinations
- Extensible adapter pattern for adding new tools
- Runs as a separate process — agents connect via `mcp_client.py`

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-green?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-purple?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-orange?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-Agent%20Framework-teal?style=flat-square)

- **LangGraph** — stateful multi-agent workflow with HITL checkpoints and supervisor routing
- **MCP (Model Context Protocol)** — custom server for domain-specific tool adapters
- **FastAPI** — async web API with travel planning and approval endpoints
- **LangChain** — LLM integration and tool binding
- **nest_asyncio** — allows sync convenience wrappers to call async MCP helpers
- **Python 3.10+** — core runtime

---

## Project Structure

```
Multi-Agent-System-LangGraph-MCP/
│
├── app.py                          # FastAPI app — routes and web server
├── backend.py                      # Core agent orchestration logic
├── mcp_client.py                   # Client helpers for MCP server interaction
├── custom_weather_mcp_server.py    # Example MCP server — weather adapter
│
├── templates/                      # Jinja2 HTML templates
│   └── index.html
│
├── static/                         # Frontend assets
│   ├── css/
│   └── js/
│
├── requirements.txt
├── .env.example
├── Dockerfile
└── README.md
```

---

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/Saqib00712/Multi-Agent-System-Using-LangGraph-MCP-Supervisor-Guardrails-HITL.git
cd Multi-Agent-System-Using-LangGraph-MCP-Supervisor-Guardrails-HITL
```

### 2. Create virtual environment
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1      # Windows PowerShell
source .venv/bin/activate       # Mac/Linux
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Set up environment variables
```bash
cp .env.example .env
```
Edit `.env` with your API keys — required by LangGraph, LangChain, and any connected adapters.

### 5. Start the MCP server (separate terminal)
```bash
python custom_weather_mcp_server.py
```

### 6. Run the FastAPI app
```bash
# Option A
python app.py

# Option B
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

### 7. Open in browser
```
http://127.0.0.1:8000
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/travel` | Create or resume a travel planning thread |
| POST | `/api/travel/approve` | Approve or request revisions for a draft plan |
| GET | `/health` | Health check and active features list |

### POST /api/travel
```json
{
  "message": "Plan a 5-day trip to Tokyo in April",
  "thread_id": "optional-thread-id"
}
```

### POST /api/travel/approve
```json
{
  "thread_id": "your-thread-id",
  "approved": true,
  "feedback": "optional revision notes"
}
```

---

## Key Concepts Covered

- **LangGraph HITL checkpoints** — interrupting workflow execution for human review before resuming
- **Supervisor agent pattern** — one agent coordinating multiple sub-agents in a workflow
- **Input guardrails** — validating and filtering user requests before any agent processing
- **MCP (Model Context Protocol)** — domain-specific tool servers that agents connect to via client helpers
- **Thread-based state** — each conversation maintains independent state via `thread_id`
- **Async FastAPI + sync backend** — `nest_asyncio` bridging async MCP calls inside sync wrappers
- **Draft-and-approve pattern** — AI generates, human reviews, agent revises — no auto-confirm

---

## Extending the MCP Server

Add new domain adapters by extending `custom_weather_mcp_server.py`:
```python
@mcp_server.tool()
async def get_flight_prices(origin: str, destination: str, date: str) -> dict:
    """Get flight price estimates for a route"""
    # your logic here
    return {"price": "...", "airline": "..."}
```

Connect via `mcp_client.py` — the agent automatically discovers available tools.

---

## Related Certifications

Built applying skills from the IBM **Building AI Agents and Agentic Workflows Specialization** and **Agentic AI with LangGraph, CrewAI, AutoGen and BeeAI** on Coursera.

[![IBM Badge](https://img.shields.io/badge/IBM-AI%20Agents%20Specialization-blue?style=flat-square)](https://www.credly.com/users/muhammad-saqib.361f9b8c)
[![IBM Badge](https://img.shields.io/badge/IBM-LangGraph%20%26%20Agentic%20AI-blue?style=flat-square)](https://www.credly.com/users/muhammad-saqib.361f9b8c)

---

## Author

**Muhammad Saqib**
- GitHub: [@Saqib00712](https://github.com/Saqib00712)
- LinkedIn: [muhammad-saqib](https://www.linkedin.com/in/muhammad-saqib-68b9b3374/)
- Email: saqibkhosa649@gmail.com
- Credly: [15x IBM Certified](https://www.credly.com/users/muhammad-saqib.361f9b8c)
