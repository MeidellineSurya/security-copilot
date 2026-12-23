# Security Analyst Copilot

**An AI assistant that helps security teams decide what to fix first.** It pulls in vulnerability findings from AWS Security Hub or a CSV file, ranks them by risk, and answers analysts' questions in plain English. Every answer is based on the company's own data.

**[Live demo](https://security-copilot-six.vercel.app/)** · [API docs](https://security-copilot-production.up.railway.app/docs)

> **Try it in 30 seconds:** open the demo, click **Load demo data**, then ask *"What should I fix first?"*

---

## At a glance

| | |
|---|---|
| **What** | Full-stack AI web app for cybersecurity risk analysis |
| **Role** | Solo project: product design, backend, frontend, AI integration and deployment |
| **Stack** | Python · FastAPI · Next.js · TypeScript · MongoDB · LLaMA 3.3 70B (Groq) · Pinecone · AWS · Celery + Redis |
| **Status** | Live in production on Vercel, Railway and MongoDB Atlas |

## The problem

Security scanners produce hundreds of findings. Most tools only list them. They don't help a team decide what matters most, or explain the risk to people who aren't engineers. A general chatbot can't help either: it doesn't know the company's real risks, and it will make some up.

## What it does

- **Answers questions about real findings.** For example: *"What should I fix first?"*, *"What's the business impact?"* or *"Show me only AWS issues."* Each answer ends with concrete next steps.
- **Acts on instructions.** When an analyst says *"mark the S3 issue as resolved,"* the AI updates that risk in the database.
- **Imports findings automatically** from AWS Security Hub, or from a CSV file that is checked row by row.
- **Remembers earlier conversations** across sessions, so follow-up questions keep their context.
- **Sends an email alert** when a new Critical risk appears.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/chat.png" alt="An analyst asks for the biggest risk and the quick wins. The copilot answers with prioritized findings, scores and next steps.">
      <p align="center"><em>Prioritized answers based on the company's own findings</em></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/landing.png" alt="Start screen with suggested questions and buttons to upload a CSV or load demo data.">
      <p align="center"><em>Start from a CSV upload or the demo data</em></p>
      <img src="docs/screenshots/email-alert.png" alt="Email alert listing two new Critical risks for AcmePay, with their scores.">
      <p align="center"><em>Email alert when new Critical risks appear</em></p>
    </td>
  </tr>
</table>

## Skills demonstrated

**AI and LLM engineering**
- **Retrieval-augmented generation (RAG):** the app loads the relevant findings from MongoDB before every question, so answers stay grounded in real data.
- **Agentic tool calling:** the model chooses among 4 tools (top risks, summary, search by category, update status) in a loop capped at 5 steps.
- **Long-term memory:** past conversations are stored as OpenAI embeddings in Pinecone. Searches are filtered to one assessment and keep only close matches.
- **Prompt engineering:** the system prompt asks for consultant-style answers and forbids inventing risks.

**Backend and data**
- Async REST API in FastAPI, with Pydantic validation and auto-generated OpenAPI docs
- MongoDB (Motor async driver), with aggregation pipelines for risk summaries
- AWS Security Hub integration with boto3: paginated import, severity mapping, and deduplication by finding ID
- Background jobs with Celery and Redis: a scheduled nightly sync that retries with exponential backoff
- Email alerts through Resend
- CSV import that reports errors row by row and rolls back if no row is valid

**Frontend**
- Next.js 14 (App Router), React, TypeScript and Tailwind CSS
- Chat interface with markdown answers, severity badges, suggested follow-up questions and a CSV upload flow

**Deployment**
- Frontend on Vercel, API on Railway (with health checks and automatic restarts), database on MongoDB Atlas
- Optional services (AWS, Pinecone, email) are switched off cleanly when their keys aren't set, and the rest of the app keeps working.

## How it works

```mermaid
flowchart LR
    UI["Next.js frontend<br/>(Vercel)"] --> API["FastAPI backend<br/>(Railway)"]
    API --> DB[("MongoDB Atlas<br/>assessments + risks")]
    API --> MEM["Conversation memory<br/>(Pinecone + OpenAI embeddings)"]
    API --> LLM["LLM agent<br/>(LLaMA 3.3 70B on Groq)"]
    LLM -- "tool calls" --> DB
    CSV["CSV upload"] --> API
    AWS["AWS Security Hub"] --> JOB["Nightly sync<br/>(Celery + Redis)"]
    JOB --> DB
    JOB --> MAIL["Critical-risk email<br/>(Resend)"]
```

**What happens when an analyst asks a question:**

1. The backend loads the assessment and its highest-scored risks from MongoDB.
2. It searches Pinecone for related earlier conversations.
3. It builds a structured summary (company, risks, IDs, fixes) and sends it to the model along with the tools.
4. The model calls tools as needed, such as updating a risk's status, then writes its answer.
5. The exchange is saved to Pinecone for future sessions.

## Engineering decisions

- **Grounded answers.** The model sees only the retrieved data and is told never to invent risks. Real database IDs are included, so its actions change the right record.
- **Bounded agent loop.** Tool calling stops after 5 steps. If the model prints raw function-call text instead of calling a tool, that text is removed before the user sees it.
- **Contained failures.** If the memory service is down, the question is still answered.
- **Safe re-syncs.** AWS findings are matched on their Security Hub ID, so running the sync again updates findings instead of duplicating them.

## Roadmap

- Connect more scanners (Nessus and others)
- Add a risk dashboard next to the chat
- Add a "consultant mode" that adjusts tone for executives or engineers
- Add user accounts with per-team access
- Save chat history for each assessment

---

<details>
<summary><strong>Run it locally</strong></summary>

### Prerequisites
Python 3.11, Node.js 18+, MongoDB (local or Atlas) and a [Groq](https://console.groq.com) API key.

### 1. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# Required: GROQ_API_KEY, MONGODB_URI
# Optional: AWS, Redis, Resend, Pinecone and OpenAI keys
```

Start MongoDB, if you run it locally:
```bash
brew services start mongodb-community  # macOS
# or: docker run -d -p 27017:27017 mongo
```

Run the API:
```bash
uvicorn app.main:app --reload --port 8000
```

API docs: http://localhost:8000/docs

Optional: run the nightly AWS sync worker (needs Redis):
```bash
celery -A app.core.celery_app worker --loglevel=info
celery -A app.core.celery_app beat --loglevel=info
```

### 2. Frontend

```bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev
```

App: http://localhost:3000

### 3. Load demo data

Click **Load demo data** in the app, or run:

```bash
curl -X POST http://localhost:8000/assessments/seed
```

This adds 7 realistic risks for a fictional fintech company, AcmePay.

### Project structure

```
backend/app/
  api/        # Routes: copilot, assessments, upload, sync
  core/       # Settings, Celery setup
  db/         # MongoDB connection
  models/     # Pydantic schemas
  services/   # Retrieval, context builder, LLM agent, tools,
              # embeddings, AWS sync, CSV parser, email alerts
  tasks/      # Scheduled background jobs

frontend/src/
  app/        # Next.js pages
  components/ # ChatMessage, CSVUpload, SuggestedPrompts, SeverityBadge
  lib/        # API client
  types/      # TypeScript types
```

### Deployment

- **Backend (Railway):** set every variable from `backend/.env.example` under the Variables tab. Health check: `/health`
- **Frontend (Vercel):** point `NEXT_PUBLIC_API_URL` at the Railway URL

</details>
