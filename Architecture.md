# SKETU Architecture

- **Frontend (`frontend/`)**: Vite 5 + React 18 SPA (`src/App.jsx`, `src/Pages.jsx`, `src/data.js`, `src/ui.jsx`, `src/styles.css`), tested with `node --test`, deployed on **Vercel**.
- **Backend (`backend/`)**: Django 5.2 LTS + Django REST Framework (`apps.core`, `apps.jobs`), tested with `pytest`, `bandit`, and `pip-audit`.
- **Matching Engine**: Two-Stage Bayesian matching (`compute_stage1_prior`, `compute_stage2_posterior`) bounded to `[0.0, 1.0]`.
- **CI/CD & Security**: GitHub Actions (`SKETU CI`, `CodeQL`, `PR Labeler`), `Dependabot` (5-day cooldown), and `protect-main` branch ruleset.