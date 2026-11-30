# Hasan Mahir Ateş

### Backend & AI Systems Architect
Production RAG/LLM systems · distributed backends · 7+ years

[matesh.dev](https://matesh.dev) · [hello@matesh.dev](mailto:hello@matesh.dev) · [LinkedIn](https://www.linkedin.com/in/hasan-mahir-ates/)

## About

I design and build backend and AI systems — from architecture through implementation to production operations. Over 7 years I have shipped distributed systems across defense, IoT, data governance and fintech.

- **Sports Digitale** — Software Engineer (AI & SaaS Platforms). Building the shared microservices foundation for AI-native sports products: Node.js for orchestration, Python (FastAPI) for ML workloads, RAG and LLM integration, computer-vision backends.
- **Fabula Labs, LLC** (Delaware) — Founder & Principal Architect. My own products and B2B engagements.

## Work with me

- **B2B contracts** through Fabula Labs, LLC — W-9, MSA, invoicing in USD.
- **US hours:** reliable overlap with US Eastern business hours (09:00–17:00 ET).
- Also open to **full-time senior/staff roles** and to relocation.

## Selected work

- **[Aurelia](https://aurelia.fabulalabs.net)** — AI selfie analysis mobile app: reveals your aura color from a single photo. Flutter (iOS & Android), Supabase backend, subscription billing via RevenueCat, automated store releases with fastlane. [App Store](https://apps.apple.com/app/id6791504746) · [Google Play](https://play.google.com/store/apps/details?id=net.fabulalabs.aurelia)
- **[notifd](https://github.com/hasanmahira/notifd)** — Open-source, event-driven notification delivery service in Go: async priority queues (Asynq + Redis), 100 msg/s per-channel rate limiting, idempotency, retries with dead-letter queue, circuit breaker, real-time status over WebSocket, OpenAPI docs, Docker Compose.

More case studies on **[matesh.dev](https://matesh.dev)**.

## Open source contributions

- **[Celery](https://github.com/celery/celery)**: [Requeue an acks_late task when storing STARTED fails with a retryable backend error (#11014)](https://github.com/celery/celery/pull/11014), merged. Fixes a 3-year-old bug (#8588): during a result backend outage, workers acked and lost tasks without running them. The worker now retries storing task state with a bounded backoff, stops before the task's time limit, and requeues tasks that never ran.
- **[Celery](https://github.com/celery/celery)**: [Don't fail to set up the database backend while the database is down (#11193)](https://github.com/celery/celery/pull/11193), merged. Found and reported a regression (#11189): with the database result backend, a short database outage made `send_task` fail and stopped the worker from starting. The backend now logs a warning and creates its tables on first use.
- **[tRPC](https://github.com/trpc/trpc)**: [docs: document content-type mapping and link compatibility (#7619)](https://github.com/trpc/trpc/pull/7619), merged. How the HTTP adapter picks a content-type handler, the 405/415 responses, and which links can send FormData and binary inputs.

## Tech stack

| | |
|---|---|
| **Expert** | TypeScript · Python (FastAPI) · PostgreSQL · Docker |
| **Production** | Node.js · Go · C# (.NET) · Kubernetes · Redis · RabbitMQ · MongoDB · React · AWS · GCP |
| **Working knowledge** | Rust · C++ · Kafka · Elasticsearch · RAG (LangChain) |
| **Currently learning** | LlamaIndex · Pinecone · Weaviate |

**Languages:** Turkish (native) · English (C1, professional working proficiency)

## Focus areas

- **RAG & LLM grounding** — pipelines that check LLM answers against source-of-truth data before they reach users.
- **Backend & distributed systems** — microservices on Kubernetes with PostgreSQL, MongoDB and RabbitMQ.
- **Computer vision for sports analytics** — pose estimation and high-resolution video pipelines.

Side projects: multiplayer game systems in Unreal Engine (C++).
