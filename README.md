# Resume JD Compare AI

An AI-powered resume and job description analysis platform that helps job seekers understand their compatibility with a role, identify skill gaps, and improve their resumes using evidence-based AI suggestions.

## Features

- **Resume Parsing:** Extract candidate information from PDF and DOCX resumes.
- **Job Description Analysis:** Identify required skills, preferred skills, qualifications, and responsibilities.
- **AI Resume Matching:** Evaluate resume compatibility and generate a match score.
- **Skill Gap Analysis:** Classify skills as demonstrated, listed, academic, or missing based on resume evidence.
- **Resume Improvement:** Generate personalized professional summary, experience, and project suggestions.
- **RAG Pipeline:** Retrieve relevant resume evidence using embeddings and Qdrant.
- **Multi-step AI Workflow:** Orchestrate the analysis pipeline using LangGraph.
- **MCP Integration:** Expose resume evidence search and candidate profile retrieval through MCP tools.
- **Technical Analytics:** Track LLM token usage, estimated API costs, and workflow execution times.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Streamlit |
| Backend | FastAPI |
| AI / LLM | Groq API, GPT-OSS |
| AI Workflow | LangGraph |
| RAG | Sentence Transformers |
| Vector Database | Qdrant |
| Structured Outputs | Pydantic |
| MCP | Model Context Protocol |
| Language | Python 3.12 |
| Package Manager | uv |

## Architecture

```text
             Streamlit Frontend
                     |
                     v
               FastAPI Backend
                     |
                     v
              LangGraph Workflow
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
  Resume         Job Analysis   RAG Retrieval
  Extraction                    (Qdrant)
       |             |             |
       +-------------+-------------+
                     |
                     v
               AI Matching
                     |
                     v
             Resume Suggestions
                     |
                     v
              Results Dashboard
```

## Project Structure

```text
resume_pilot/
├── backend/
│   ├── api/
│   ├── core/
│   ├── mcp_server/
│   ├── rag/
│   ├── repositories/
│   ├── schemas/
│   ├── services/
│   └── workflows/
├── frontend/
│   └── app.py
├── src/
├── data/
├── pyproject.toml
├── uv.lock
├── .env.example
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.12+
- uv package manager
- Groq API key
- Qdrant Cloud account (optional for local development)

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Resume-JD-Compare-AI.git
cd Resume-JD-Compare-AI
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b

# Optional: Qdrant Cloud
QDRANT_URL=
QDRANT_API_KEY=

# Optional: Local Qdrant storage path
QDRANT_PATH=./qdrant_data
```

### 4. Start the backend

```bash
uv run uvicorn backend.main:app --reload
```

Backend API documentation:

`http://127.0.0.1:8000/docs`

### 5. Start the frontend

Open another terminal:

```bash
uv run streamlit run frontend/app.py
```

The application will be available at:

`http://localhost:8501`

## AI Engineering Concepts Demonstrated

- Large Language Model integration
- Prompt engineering
- Structured LLM outputs
- Retrieval-Augmented Generation (RAG)
- Embeddings and semantic search
- Vector databases
- LangGraph workflow orchestration
- Model Context Protocol (MCP)
- Evidence-grounded AI evaluation
- Token usage and API cost tracking

## Important Notes

- A missing skill indicates that the submitted resume does not provide sufficient evidence of that skill. It does not establish that the candidate lacks the skill.
- Resume suggestions are advisory and must be verified by the user.
- The original resume is not automatically modified.
- Match scores are AI-generated estimates, not guarantees of hiring outcomes.
- Application emails are drafts and are not automatically sent.

## Disclaimer

This project is intended for educational, portfolio, and demonstration purposes. Do not upload sensitive personal resumes to a publicly accessible deployment without appropriate privacy and security protections.

## Author

**Saurabh Sinha**

Built as an AI engineering portfolio project.