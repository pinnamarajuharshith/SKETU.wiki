# Contribution & Update Guidelines

`main` is protected by `protect-main` (PRs required, linear history / Squash and merge, all 7 status checks required).

1. Branch from `origin/main`: `git checkout -b feat/<topic> origin/main`
2. Link a **SKETU Roadmap** issue in your PR description: `Closes #<issue-number>`
3. Never commit `.env` files, API keys, or webhook secrets (see `SECURITY.md`)
4. Run backend (`pytest -v`) and frontend (`node --test frontend/tests/app.test.mjs`) tests before pushing
5. Open a PR and wait for all required checks (`Functional & Security Tests`, `Next.js 16 Build, Test & Typecheck`, `Secret Scan`, `Dependency Review`, `CodeQL`, `Vercel`) to pass