<div align="center">
  <img src="chore.png" width="120" alt="ChoreoAI logo" />
  <h1>ChoreoAI</h1>
  <p><strong>Self-serve platform that deploys AI automation stacks — n8n, Langflow, Flowise — with a realtime voice-agent add-on.</strong></p>
  <p>
    <img alt="Status: production 2025" src="https://img.shields.io/badge/status-production%202025-2ea44f?style=flat-square">
    <img alt="Source: private" src="https://img.shields.io/badge/source-private-lightgrey?style=flat-square">
    <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
    <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
    <img alt="Vue" src="https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white">
    <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
    <img alt="LiveKit" src="https://img.shields.io/badge/LiveKit-00A8E8?style=flat-square&logo=livekit&logoColor=white">
  </p>
</div>

> **Status:** built and operated as a production SaaS in 2025 (50 backend commits, 30 frontend commits, Aug–Sep 2025). The public domain `choreoai.us` is now offline and the source stays private because it contains infrastructure credentials and customer data. This repository is the public case study.

---

## The problem

Deploying n8n, Langflow or Flowise for a client is easy once. Doing it for 50 clients is not: every customer needs an isolated instance, a subdomain, TLS, upgrades, a trial, an invoice, and someone to call when it breaks.

ChoreoAI turned that manual work into a self-serve product: sign up, verify email, pay, and get a running automation instance on your own subdomain in minutes — with an optional voice agent attached.

## What customers got

- **One-click automation instances** — n8n / Langflow / Flowise deployed per customer, isolated in their own Kubernetes namespace, reachable on a custom subdomain.
- **Custom domains** — point your own domain at the instance, TLS handled automatically.
- **Stripe billing** — 3-day trial, then self-serve subscription tiers; plan limits enforced in the control plane.
- **LiveKit voice agent** — an add-on realtime assistant with STT, LLM, TTS and VAD, deployed next to the customer's instance with per-tenant LiveKit keys.
- **Built-in automation templates** — AI news digest, TikTok post automation, B2B lead generation, dental-office assistant, AI prospecting bot.
- **Email lifecycle** — verification, welcome, trial reminders, newsletter, unsubscribe.

## Architecture

```mermaid
flowchart TB
  FE["Vue 3 dashboard<br/>choreoai.us"] -->|REST + Clerk session| API["FastAPI control plane"]

  API --> COSMOS[("Azure Cosmos DB<br/>users · plans · waitlist")]
  API --> STRIPE["Stripe<br/>subscriptions + payment intents"]
  API --> ACS["Azure Communication Services<br/>verification + reminders"]
  API --> REDIS[("Redis")]
  API --> AKS["AKS API<br/>Germany · Canada"]

  AKS --> NS1["namespace user-A<br/>n8n + service + ingress + TLS"]
  AKS --> NS2["namespace user-B<br/>n8n + service + ingress + TLS"]
  AKS --> LK["LiveKit server + agent<br/>per-tenant keys"]

  LK --> VA["Voice agent<br/>STT Deepgram · LLM OpenAI<br/>TTS Cartesia · VAD Silero"]
```

**How a signup flows:** register → email verification (Azure Communication Services) → 3-day trial → Stripe checkout → plan is written to Cosmos → the control plane creates a namespace, service account, RBAC binding, deployment, service and ingress via the Kubernetes API → the customer lands on their own subdomain.

## The hard parts

**1. Multi-tenant provisioning was the core product.**
Each customer is a namespace (`user-{id}`) with its own ServiceAccount, RoleBinding and LiveKit secret. The control plane talks to AKS through the Kubernetes Python client, checks ingress-name collisions, waits for pods to become ready, and returns a URL only when the instance actually responds. A wrong move here means one customer seeing another's workflows.

**2. Two clouds, one control plane.**
AKS in **Germany** (data residency for GDPR) and **Canada**, chosen per customer. Region selection, cluster credentials and ingress checks are isolated behind `k8s_utils.py` so the rest of the API never touches cloud specifics.

**3. Billing that matches reality.**
Trials expire, plans change, limits are enforced (`n8n_instances` per tier), and Stripe webhooks and payment intents have to stay consistent with the Cosmos records. A scheduled job sends trial reminders and downgrades expired accounts.

**4. Voice agents are a latency product.**
The agent streams STT → LLM → TTS with Silero VAD and interruption handling. Provider choice is environment-driven, so the same image runs Deepgram + OpenAI + Cartesia in production and can be reconfigured without a rebuild. Shared HTTP/LLM clients and response caching keep the baseline fast enough to feel like a conversation.

**5. Ops for a one-person team.**
Redis for shared state, Horizontal Pod Autoscaler on the API, cert-manager/Let's Encrypt cluster issuers per region, health/readiness probes, and structured timing logs to isolate latency regressions.

## Stack

| Layer | Tech |
| --- | --- |
| Frontend | Vue 3, Vite, Pinia, Tailwind, Clerk |
| API | Python, FastAPI, Uvicorn, APScheduler |
| Data | Azure Cosmos DB, Redis, SQLite (local/dev) |
| Infrastructure | Azure AKS, Kubernetes Python client, cert-manager, HPA, ingress per region |
| Voice | LiveKit, Deepgram (STT), OpenAI (LLM), Cartesia / ElevenLabs / PlayHT (TTS), Silero VAD |
| Billing | Stripe subscriptions, payment intents, webhooks |
| Email | Azure Communication Services, Resend |
| Deploy | Docker, GitHub Actions, Vercel (frontend) |

## Results

- Self-serve funnel from landing page to a running instance, no manual onboarding.
- Two production regions with per-customer isolation and automatic TLS.
- Three subscription tiers plus a trial, with plan limits enforced by the API.
- A separate voice-agent product running on the same billing and deployment backbone.

## What I'd do differently

- **Postgres instead of mixed Cosmos + SQLite.** The dev/prod split caused avoidable drift.
- **A provisioning state machine.** Some flows relied on "create and wait"; explicit states (`queued → provisioning → ready → failed`) with retries would be more robust.
- **Terraform for the clusters.** The AKS setup was scripted; infrastructure-as-code would make the second region boring.

## Related

- [choreo](https://github.com/AinaLuc/choreo) — the original landing page for the product
- [livekit-agent](https://github.com/AinaLuc/livekit-agent) — the config-driven voice agent that powers the add-on
- [chabotbackend](https://github.com/AinaLuc/chabotbackend) — FastAPI + Supabase RAG backend used in the same product family (private)

---

*Source code available on request. Happy to walk through the provisioning flow or the billing model in an interview.*
