AI Agent Workflow Builder

A multi-tenant serverless workflow automation platform that chains LLM tasks, HTTP requests, conditional branches, and PostgreSQL database writes. Workflows can be triggered via webhooks, database row changes, cron schedules, or manual runs—complete with human-in-the-loop approval gates and live GraphQL subscription updates.
---
Key Features
Multi-Step Workflow Orchestration: Visual node-based execution engine supporting chained LLM prompts, external REST API calls, conditional branching, and direct PostgreSQL mutations.
Flexible Trigger Architecture: Execute workflows automatically via incoming HTTP webhooks, PostgreSQL database row triggers, scheduled cron jobs, or on-demand manual runs.
Human-in-the-Loop Approval Gates: Pause workflow execution at critical steps until an authorized organization member approves or rejects the action.
Real-Time Execution Monitoring: Live status streaming and step-by-step logs powered by Hasura GraphQL subscriptions and Apollo Client.
Enterprise-Grade Multi-Tenancy: Strict organization-level data isolation enforced at the database layer using Hasura Row-Level Security (RLS) against an `org\_members` membership table.
Idempotent Execution Engine: Prevents duplicate webhook or cron runs under concurrency using atomic PostgreSQL `UPDATE ... RETURNING` state claims.
Defense-in-Depth Security & Reliability:
SSRF Protection: Validates outbound HTTP targets and blocks private, loopback, link-local, and cloud-metadata IP ranges.
Server-Side Secret Management: All LLM and third-party API keys remain strictly isolated within server-side serverless functions.
Fault Tolerance: Built-in exponential-backoff retries and per-organization execution quotas.
---
Tech Stack
Layer	Technologies
Frontend	Next.js 14 (App Router), React, Apollo Client
API & Real-Time	Hasura GraphQL Engine, GraphQL Subscriptions
Backend & Compute	Node.js Serverless Functions
Database & Auth	PostgreSQL, Nhost Auth, Row-Level Security (RLS)
---
Architecture Overview
```text
┌──────────────────────┐       GraphQL / Subscriptions       ┌──────────────────────────┐
│   Next.js 14 Client  │ ◄─────────────────────────────────► │   Hasura GraphQL Engine  │
│   (Apollo Client)    │                                     │   (RLS via org\_members)  │
└──────────────────────┘                                     └────────────┬─────────────┘
                                                                          │
┌──────────────────────┐       Atomic UPDATE RETURNING       ┌────────────▼─────────────┐
│  Triggers            │ ──────────────────────────────────► │       PostgreSQL         │
│  • Webhooks          │                                     │  (Workflows, Runs, Logs) │
│  • Cron Schedules    │                                     └────────────▲─────────────┘
│  • DB Row Events     │                                                  │
└──────────┬───────────┘                                                  │
           │                                                              │
           ▼                                                              │
┌─────────────────────────────────────────────────────────────────────────┴─────────────┐
│                            Node.js Serverless Execution Worker                        │
│  • SSRF IP Filter   • Exponential-Backoff Retries   • LLM \& HTTP Steps   • Quotas     │
└───────────────────────────────────────────────────────────────────────────────────────┘
```
---
Getting Started
Prerequisites
Node.js `>= 18.x`
PostgreSQL `>= 15` (or an active Nhost project)
Hasura CLI (optional, for applying metadata and migrations)
Installation
Clone the repository:
```bash
   git clone https://github.com/kunalShidling/<repo-name>.git
   cd <repo-name>
   ```
Install dependencies:
```bash
   npm install
   ```
Configure environment variables:
Create a `.env.local` file in the root directory and configure your Nhost/Hasura and LLM provider credentials:
```env
   NEXT\_PUBLIC\_NHOST\_SUBDOMAIN=your-nhost-subdomain
   NEXT\_PUBLIC\_NHOST\_REGION=your-nhost-region
   HASURA\_GRAPHQL\_ADMIN\_SECRET=your-admin-secret
   LLM\_API\_KEY=your-server-side-llm-api-key
   ```
Run the development server:
```bash
   npm run dev
   ```
Open http://localhost:3000 in your browser.
---
Security Highlights
Row-Level Security (RLS): Every workflow, execution log, and secret reference is scoped to an `organization\_id`, verified against `org\_members` for every GraphQL query, mutation, and subscription.
SSRF Mitigation: Outbound HTTP workflow nodes resolve hostnames prior to dispatch and reject requests targeting `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, and `169.254.169.254`.
---
Author
Kunal A Shidling
GitHub: @kunalShidling
LinkedIn: Kunal Shidling
