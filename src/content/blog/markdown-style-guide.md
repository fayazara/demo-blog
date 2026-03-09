---
title: 'D2 Architecture Reference'
description: 'A technical reference for the D2 agent architecture — Workers, Durable Objects, Service Bindings, and the data flow between modules.'
pubDate: 'Feb 01 2026'
heroImage: '../../assets/blog-placeholder-1.jpg'
---

This post serves as a technical reference for D2's architecture. It covers the key components, how they connect, and the data flow between modules.

## System Components

| Component | Runtime | Purpose |
| --------- | ------- | ------- |
| Router Worker | Workers | Request routing and Service Binding orchestration |
| Ingest Worker | Workers | Community signal crawling and ingestion |
| Analysis Worker | Workers + AI | Sentiment analysis and trend detection |
| Content Engine | Workers + AI | Content generation and drafting |
| Feedback Pipeline | Workers + DO | Feedback aggregation and reporting |
| Dashboard | Workers + Static Assets | Real-time monitoring interface |

## Service Binding Topology

D2 uses Service Bindings for zero-latency communication between Workers:

```
Router Worker
  ├── Ingest Worker
  │     └── Analysis Worker
  │           ├── Content Engine
  │           └── Feedback Pipeline
  └── Dashboard (Static Assets)
```

## Data Flow

1. External signals enter through the **Ingest Worker**
2. Parsed signals are classified by the **Analysis Worker**
3. Content signals route to the **Content Engine** for drafting
4. Feedback signals route to the **Feedback Pipeline** for aggregation
5. All modules report metrics to the **Dashboard** via WebSocket

## Configuration

D2's router uses environment variables for route configuration:

```json
{
  "routes": [
    { "path": "/", "worker": "website" },
    { "path": "/blog", "worker": "blog" },
    { "path": "/docs", "worker": "docs" },
    { "path": "/dashboard", "worker": "dashboard" }
  ]
}
```

## Durable Object Classes

- **CommunityTracker** — Rolling window of processed signals with deduplication
- **FeedbackAggregator** — Groups related signals across platforms
- **ContentPlanner** — Manages content queue, publication history, and scheduling
- **SessionManager** — Handles WebSocket connections for the real-time dashboard

## Workers AI Models

D2 uses several Workers AI models for different tasks:

- **Text classification** — Signal routing and sentiment analysis
- **Text generation** — Content drafting and response generation
- **Embeddings** — Semantic similarity for deduplication and trend clustering

## Deployment

Each module deploys independently. The router Worker's Service Bindings automatically pick up the latest version of each module without requiring a router redeployment.

```bash
# Deploy a single module
cd modules/content-engine
npx wrangler deploy

# The router automatically routes to the updated worker
```
