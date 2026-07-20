# Folder Structure

The project uses a monorepo structure simulating a production-grade environment.

```text
Quorra/
├── apps/
│   ├── web/                # React frontend
│   └── api/                # FastAPI backend
├── packages/
│   ├── shared/             # Shared types, utilities
│   └── ui/                 # Reusable React components
├── docker/                 # Deployment configs
├── docs/                   # PRD, Architecture, and Setup guides
├── scripts/                # Database migrations and seed scripts
├── evaluation/             # Golden datasets for continuous benchmarking
└── .github/                # CI/CD pipelines
```
