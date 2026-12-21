# AstraFlare

Geospatial intelligence platform for contextual analysis of satellite-detected thermal anomalies. Developed as a 2026 hackathon team project.

## Problem
Satellite hotspots alone cannot reliably distinguish industrial incidents, persistent industrial heat and wildland fires. AstraFlare combines thermal observations with contextual information to support human review.

## Architecture
```mermaid
flowchart LR
 A[NASA FIRMS] --> B[TypeScript ingestion API]
 B --> C[(PostgreSQL)]
 C --> D[Python ML service]
 D --> E[Prediction verification]
 E --> C
 C --> F[Analytics frontend]
```

| Component | Responsibility |
|---|---|
| [backend](backend/) | TypeScript/Express ingestion, persistence and prediction verification |
| [ml](ml/) | Python classification and risk analysis, FastAPI service |
| [frontend](frontend/) | Visual analytics and prediction presentation |
| [Technical walkthrough](walkthrough.md) | Migration details, architecture and API contracts |

## Getting started
Clone this repository. Configure PostgreSQL and the required service credentials locally; never commit credentials. Install dependencies separately in the backend, frontend and ML directories using their manifests. The backend development command documented in the walkthrough is `npm run dev`; consult the walkthrough for service integration and prediction submission endpoints.

## My contribution
Team leadership and AI/ML architecture, research, data preparation, model evaluation and integration coordination.

## Limitations
This is a prototype for decision support, not a validated emergency alert system. Predictions require contextual verification and human judgment. No production uptime or operational accuracy is claimed.
