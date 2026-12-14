# Prism-Building-and-Deploying-an-Enterprise-RAG-Solution-on-AWS
Prism is a full enterprise RAG platform, not a notebook demo. Document ingestion, permission-aware retrieval, guardrails, human approvals, audit, conversation memory, observability and automated deployment, built end to end.


# Prism: Building and Deploying an Enterprise RAG Solution on AWS

**Prism is a full enterprise RAG platform, not a notebook demo. Document ingestion, permission-aware retrieval, guardrails, human approvals, audit, conversation memory, observability and automated deployment, built end to end.**

![Architecture](assets/prism-enterprise-rag-architecture-detailed.png)

---

## Why this project exists

Most RAG examples stop at "embed, retrieve, generate". That is the easy 10 percent. Enterprises do not reject AI assistants because the answers read badly. They reject them because nobody can say who is allowed to see which answer, what the system does when it has no evidence, or who approved a sensitive action.

This project builds the other 90 percent. Every feature here maps to a question a security review or an architecture review board would actually ask:

| Review question | What this codebase does about it |
| --- | --- |
| Who can see what? | Per-tenant Pinecone namespaces plus an ACL metadata filter on every query. Retrieval only returns chunks the caller's groups or ownership allow. |
| What happens with no evidence? | A dedicated refusal path. Below the relevance threshold, the system states it cannot find an authorised answer. It never guesses. |
| How do you stop prompt injection? | Deterministic input patterns block jailbreak attempts before any model call, and retrieved passages are explicitly framed to the model as untrusted data, never instructions. |
| Can the model leak secrets? | An output guardrail scans every answer for private keys, access key patterns and credential assignments before the user sees it. |
| Who approved that? | Action-like requests (delete, export, policy updates) pause into an approvals queue. An admin decision is recorded and never auto-executes anything. |
| Can you prove what happened? | Uploads, guardrail blocks, ingestion results and approval decisions all land in an audit table. |
| How does it ship? | Three-stage GitHub Actions pipeline: syntax gate, image build to Amazon ECR versioned by commit SHA, deployment to EC2 through a self-hosted runner with secret validation and a live health check. |

## Architecture

Three planes, deliberately separated:

**1. Ingestion plane.** The browser requests an upload slot from FastAPI and receives a presigned S3 URL with a five-minute expiry, so files never pass through the application server. On completion, the worker pulls the object, enforces a 10 MB cap and a PDF magic-byte check, parses PDF, DOCX, TXT or MD, chunks text at 1,200 characters with 180 overlap, embeds each chunk with Amazon Bedrock Titan Text Embeddings V2 (1,024 dimensions, normalised) and upserts to Pinecone in batches of 50. Chunk metadata carries document id, title, page, owner and allowed groups, which is what makes permission-aware retrieval possible later. Document status moves through a pending, processing, ready, failed state machine guarded by a row lock, so concurrent completions cannot double-process a file.

**2. Answer plane.** A five-node LangGraph state machine:

```
guard -> retrieve -> (route) -> generate -> validate
                        \-> no_evidence
```

- `guard` blocks injection patterns deterministically, and every block is audited.
- `retrieve` embeds the query (folding in the previous user question so follow-ups like "summarise that" still retrieve well), searches Pinecone inside the caller's tenant namespace with an ACL filter, and drops matches below a 0.25 relevance score.
- `route` sends the state to `generate` only when evidence survived the filter; otherwise `no_evidence` returns an honest refusal.
- `generate` calls Amazon Nova Lite through the Bedrock Converse API at temperature 0.1 with a system prompt that restricts the model to the retrieved passages and requires numbered citations.
- `validate` scans the output for sensitive patterns before anything is returned.

Around the graph: PostgreSQL stores conversation turns and rehydrates the last six for context, a keyword-triggered human-in-the-loop queue intercepts action-like requests, and GlassFlow Rius provides OpenTelemetry-native traces of every node with content capture off by default.

**3. Delivery plane.** Docker image on Python 3.12 slim running as a non-root user, pushed to Amazon ECR tagged with the commit SHA, deployed by a self-hosted GitHub Actions runner on EC2 that validates all 19 required secrets before starting the container and fails the deployment unless a live health check passes.

## Technology choices, and the reasoning

| Decision | Why |
| --- | --- |
| Presigned S3 uploads | Keeps large files off the API server, keeps the bucket private, and bounds exposure with a short expiry. |
| Metadata ACL filter in the vector store | Permissions enforced at retrieval time, inside the query, not bolted on after generation where leaks already happened. |
| Deterministic guardrails over an LLM judge | Regex guardrails are predictable, auditable, cheap and fast. The right first layer, with managed Bedrock Guardrails as the production upgrade. |
| Explicit refusal threshold | A grounded "I cannot find an authorised answer" preserves trust. A fluent hallucination destroys it. |
| Approvals record decisions, never execute them | Human-in-the-loop is a control point, not an automation trigger. The decision trail is the product. |
| Self-hosted runner for deployment | No inbound SSH, no exposed keys on the laptop. The EC2 host pulls its own workload. |
| Tracing with content capture off | You can debug latency and failure paths without shipping user documents to a third party. |

## What I would change for production

Shipping this taught me more than building it. The honest gap list:

- Replace the demo identity context with Amazon Cognito or IAM Identity Center, and derive tenant, subject and groups from verified tokens.
- Move ingestion off the request path: S3 event notifications into SQS with a worker pool and a dead-letter queue, instead of synchronous processing on the completion call.
- Swap static AWS keys for task roles, and GitHub OIDC federation for the pipeline.
- Add Amazon Textract for scanned PDFs, which the current extractor correctly rejects rather than silently indexing nothing.
- Put the container behind an ALB with an Auto Scaling group and blue-green deployment rather than a stop-and-swap on one instance.
- Layer managed Bedrock Guardrails and a retrieval evaluation harness (groundedness, citation precision, refusal correctness) on top of the deterministic checks.

## Running it locally

```bash
git clone https://github.com/anuagarwaluk/Building-Deploying-Enterprise-RAG-Solution.git
cd Building-Deploying-Enterprise-RAG-Solution
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # fill in AWS, Pinecone and PostgreSQL settings
uvicorn app.main:app --reload
```

You will need: an AWS account with Bedrock model access enabled for Titan Text Embeddings V2 and Nova Lite, a private S3 bucket, a Pinecone API key (the app creates the serverless index if missing and verifies dimension and metric), and a PostgreSQL database. Never commit `.env`; the repo ships only `.env.example`.

## API surface

| Endpoint | Purpose |
| --- | --- |
| `POST /api/documents/uploads` | Validate file type, create the document record, return a presigned S3 URL |
| `POST /api/documents/complete` | Trigger ingestion for an uploaded object |
| `GET /api/documents` | List documents the caller is permitted to see |
| `POST /api/chat` | Guardrail check, HITL interception, then the LangGraph pipeline |
| `GET /api/approvals` and `POST /api/approvals/{id}/decision` | Admin review queue |
| `POST /api/feedback` | Thumbs rating plus note, stored for quality review |
| `GET /api/admin/metrics` and `GET /api/admin/guardrails` | Operational counters |
| `GET /health/live` and `GET /health/ready` | Liveness, and readiness with a real database check |

## Project structure

```
app/
  main.py           FastAPI app, routes, HITL interception
  graph.py          LangGraph state machine (guard, retrieve, generate, validate)
  aws.py            Bedrock embedding and Converse calls
  vector.py         Pinecone index lifecycle, namespaces, ACL-filtered search
  guardrails.py     Deterministic input and output checks
  memory.py         Conversation history in PostgreSQL
  db.py             Connections and audit events
  observability.py  GlassFlow Rius tracing, privacy-first defaults
worker/
  ingest.py         Parse, chunk, embed, upsert, status machine
.github/workflows/
  cicd.yaml         CI, build and push to ECR, deploy to EC2
```

## Credits

Built as the capstone of the project at Krish Naik Academy. The write-up, architecture diagram and production gap analysis in this repository are my own.

## About me

I am Anu Agarwal, a UK-based technology leader working across technical programme management and solution architecture. I have led multi-billion-dollar scale transformation programmes and on-premises-to-AWS migrations, and I build hands-on with Bedrock, RAG, agents and serverless because I believe leaders who ship earn sharper judgement than leaders who only review slides.

Connect on [LinkedIn](https://www.linkedin.com/in/agarwalanu) or browse my other builds on [GitHub](https://github.com/anuagarwaluk).
