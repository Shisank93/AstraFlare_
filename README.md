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

## API validation and testing

The ML service exposes `GET /health`, `POST /predict`, `POST /predict-and-submit`, and `POST /sync-active-anomalies`. Prediction requests validate geographic coordinate ranges. Batch synchronization reports upstream failures rather than marking rejected batches successful.

From the ML directory, run the existing acceptance suite with:

```bash
python -m unittest discover -s tests -v
```

The full acceptance suite requires the experiment CSV and trained model artifacts referenced by the tests. Obtain or regenerate these using the dataset preparation and training scripts before running artifact-dependent checks. Test results are not claimed until the suite has been executed.
