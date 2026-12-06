# Chronicle  website : [ https://chronicle-research-web.vercel.app/ ]
### Temporal Evidence Intelligence for Scientific Research

Chronicle is a research synthesis workbench designed to make AI-assisted literature analysis inspectable, traceable, and verifiable. Rather than generating opaque summaries, it links every extracted claim and synthesis finding to exact source passages, models provenance relationships, and propagates the impact of post-publication corrections or retractions across saved research reports.

> **Project Status:** Active research prototype (decision-support workbench, not an automated truth verifier). It supports private user workspaces, scholarly discovery across Crossref, OpenAlex, Semantic Scholar, and public-web leads, page-aware PDF ingestion and hybrid retrieval, four bounded research modes, optional model-assisted claim extraction and synthesis, reviewable conclusion records, an interactive provenance graph, source-event impact tracking and report versioning, audit trails, and Markdown/JSON/PDF **Evidence Passport** exports.

---

## Core Capabilities & Workflow

1. **Workspace & Run Planning:** Users sign in to create or manage owner-scoped research workspaces, submit questions with scope/time/source parameters, choose a research mode (*Quick*, *Deep*, *Academic*, or *Forensic*), and run bounded plans (including optional A–D evaluation arms for controlled single-pass vs. iterative and temporal comparisons)[cite: 4, 5].
2. **Scholarly Discovery & PDF Ingestion:** Searches Crossref, OpenAlex, Semantic Scholar, and public-web discovery snippets, merges duplicate records, and ingests user-uploaded PDFs into page-referenced passages with bounded OCR fallback for low-text pages[cite: 4, 5].
3. **Hybrid Passage Retrieval:** Combines scholarly abstract passages and selected uploaded PDF excerpts, ranking candidates via deterministic BM25 lexical retrieval with optional Hugging Face dense reranking and reciprocal-rank fusion (RRF).
4. **Claims, Citation Verification & Contextual Comparison:** Extracts structured atomic claims anchored to validated passage IDs, verifies claim-to-passage support, compares study contexts (population, method/intervention, outcome) to surface contradictions or non-comparability, and maps `Source → Passage → Claim → Conclusion` relationships in a run-scoped graph[cite: 4, 5].
5. **Human Review & Auditability:** Keeps model-inferred claims, relations, and conclusions in review-required states until inspected, logging reviewer decisions (`accept`, `reject`, `needs_review`) and state transitions with actor, timestamp, and before/after context[cite: 4, 5].
6. **Temporal Impact & Report History:** Checks post-publication metadata signals and researcher-logged source events (corrections, retractions, expressions of concern, new versions, conflicting studies, metadata changes), traverses paper and claim dependencies to flag impacted items, creates new report versions while preserving prior snapshots, and exports reproducible **Evidence Passports** in Markdown, JSON, or PDF[cite: 4, 5].

*Note: Retrieved abstracts are not full-text appraisals, public-web results are attributed discovery snippets rather than verified full text, missing graph links or status checks do not prove the absence of a relationship or event, and source events trigger human review rather than automatically marking dependent claims false[cite: 4, 5].*

---

## Repository Structure

```text
apps/web/                 Next.js + TypeScript research workbench UI
services/api/             FastAPI backend, auth, evidence, and source services
services/api/migrations/  Alembic database schema migrations
services/api/tests/       API, retrieval, temporal, and evaluation tests
docs/                     Architecture, deployment, and evaluation documentation
infra/docker-compose.yml  Local PostgreSQL, API, and web stack
.github/workflows/        API, web, and container CI workflows

Prerequisites: Docker Desktop / Docker Compose.
# Copy the root environment template (for local development only)
cp .env.example .env
docker compose -f infra/docker-compose.yml up --build
Workspace UI: http://localhost:3000

API Docs (OpenAPI): http://localhost:8000/docs

Health & Readiness: http://localhost:8000/api/v1/health and http://localhost:8000/api/v1/ready



Runtime & Security Notes:

Local Docker Compose enables single-process scheduled source-status checks by default (ENABLE_SCHEDULED_MONITORING=true). Direct API runs default to disabled and require a running server-side scheduler; avoid running multiple scheduler replicas without distributed locking.

Queued worker runs expose coarse execution checkpoints for operational visibility rather than restart tokens; expired worker leases fail for an explicit owner retry.

Replace default JWT and database credentials (JWT_SECRET_KEY of at least 32 characters, strong database password, HTTPS, and strict CORS origins) before any shared or public deployment. Uploaded files are stored privately rather than served as public static files.

Deployment Guides
Full Vercel Deployment (Frontend + API + Neon): Follow docs/deployment-vercel.md for Vercel project setup, environment variables, database migrations, and serverless upload/runtime limits.

Free-Tier Hosted Demo (Render + Neon): Use render.yaml and follow docs/deployment-free-tier.md to configure DATABASE_URL. Scheduled API checks stay off on sleeping free Render instances (an optional hourly GitHub Actions workflow uses CHRONICLE_DATABASE_URL), and ephemeral API filesystems may drop original PDFs on restart/redeploy while extracted passages persist in Neon.

Running the API Directly
cd services/api
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

# Copy .env.example to .env and configure DATABASE_URL
alembic upgrade head
uvicorn app.main:app --reload --port 8000



Model & External Provider Configuration
Chronicle isolates external integrations behind adapters and supports any OpenAI-compatible chat endpoint for optional claim extraction, citation verification, contextual comparison, and synthesis[cite: 4, 5]:

Groq (Free Tier): Create a key at Groq Console and configure:

LLM_API_KEY=<your_groq_key>

LLM_API_BASE=https://api.groq.com/openai/v1

LLM_MODEL=openai/gpt-oss-20b

Google Gemini (Free Tier): Use a Google AI Studio key and free-tier model ID with LLM_API_BASE=https://generativelanguage.googleapis.com/v1beta/openai/ (avoid sending confidential material through free-tier endpoints).

OpenAI & Embeddings: Legacy OPENAI_API_KEY, OPENAI_API_BASE, and OPENAI_MODEL variables remain supported, while dense passage reranking can optionally use configured Hugging Face embedding credentials/model.

Scholarly & Metadata Sources: Integrates with Crossref REST API, OpenAlex, Semantic Scholar, and public-web discovery leads[cite: 4, 5].

Never place secret API keys in NEXT_PUBLIC_* variables or commit credentials to source control[cite: 4, 5].

Main API Surface
Auth & Workspaces: POST /api/v1/auth/register, POST /api/v1/auth/login, GET /api/v1/auth/me, POST /api/v1/projects, GET /api/v1/projects, PATCH /api/v1/projects/{project_id}, DELETE /api/v1/projects/{project_id}

Research Runs: POST /api/v1/research/runs (execute=true), GET /api/v1/research/runs

Sources & Documents: GET /api/v1/sources/search?q=..., POST /api/v1/sources/papers, POST /api/v1/documents/upload, GET /api/v1/documents/papers/{paper_id}/passages

Claims, Graph & Review: POST /api/v1/evidence/claims, POST /api/v1/evidence/claims/{claim_id}/relations, PATCH /api/v1/evidence/relations/{relation_id}/review, GET /api/v1/evidence/runs/{run_id}/graph, GET /api/v1/evidence/runs/{run_id}/audit, GET /api/v1/evidence/runs/{run_id}/conclusions, PATCH /api/v1/evidence/conclusions/{conclusion_id}/review

Temporal Events & Exports: GET /api/v1/sources/papers/{paper_id}/status-check, POST /api/v1/sources/papers/{paper_id}/events, GET /api/v1/sources/events, GET /api/v1/evidence/runs/{run_id}/reports, GET /api/v1/evidence/runs/{run_id}/passport?format=markdown|json|pdf


Testing & Evaluation
cd services/api
pytest -q

GitHub Actions workflows in .github/workflows/ run API unit/integration tests, frontend typechecking/linting/production builds, and Docker Compose/image build checks. For benchmark design, A–D ablation arms, and reporting rules, see docs/evaluation-protocol.md.

Limitations & Responsible Use
Execution & Upload Caps: The default Vercel path runs inline and caps PDF uploads at 3 MB; a separate PostgreSQL queue worker is opt-in for Docker deployments. Original uploaded PDFs use private S3-compatible storage when configured or a private PostgreSQL blob table otherwise.

Coverage & Retrieval: Academic APIs primarily return metadata and abstracts rather than full publisher text; dense reranking is optional with BM25 as fallback; OCR is a bounded fallback for scanned or low-text pages.

Evaluation Status: Deterministic evaluation metrics, A–D arm configuration, and labelled JSONL scripts are present in the repository, while full benchmark results on external datasets remain subject to running frozen labelled splits under docs/evaluation-protocol.md[cite: 5].

Decision Support Only: Chronicle assists literature exploration, provenance inspection, and temporal review—it does not establish scientific truth or replace expert peer review[cite: 4, 5].

Additional documentation: docs/implementation-status.md, docs/evaluation-protocol.md, docs/deployment-vercel.md, and docs/deployment-free-tier.md[cite: 5].
