# infra

The shared server setup for the author's projects: one VPS, one domain, each project on a subdomain behind one shared Caddy (`edge/`). Details and the reasons: `docs/SERVER.md`.

## Rules
- Everything in English except `README.ru.md`; both READMEs change together. Conversation with the author is in Russian.
- The repository is public: no domain names, addresses, emails or secrets. They live in `.env` files on the server (`edge/.env.example` lists the variables with made-up values).
- `main` changes only through pull requests with green CI (lint, the shared Caddy configuration, gitleaks over the full history); the author answers "yes" to merging each PR. Squash merge: `gh pr merge <n> --squash --delete-branch`.
- Branches: `feat/...`, `fix/...`, `chore/...`, `docs/...`. Write PR descriptions to a file and pass `--body-file`.
- Changes on the server (copying files, restarting the shared Caddy) are agreed with the author first: every site on the server depends on it.
- Projects keep their own security headers, request limits, data, backups and deployment in their repositories; this repository only routes host names to them.
- Pre-commit hooks (`.pre-commit-config.yaml`): file hygiene, gitleaks, `english-only`. Never bypassed with `--no-verify`.
