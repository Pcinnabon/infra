**English** | [Russian](README.ru.md)

# infra

The server that hosts the author's projects: one VPS, one domain, every project on its own subdomain behind one shared [Caddy](https://caddyserver.com/) that handles HTTPS for all of them.

- `edge/` — the shared entry point: Docker Compose project with Caddy, routing by host name.
- `server/` — server-wide configuration files (SSH, automatic updates, Docker, logs).
- `docs/SERVER.md` — how the server is set up and how a project is added.

Each project (for example [LifeBase](https://github.com/BeckDenis/LifeBase)) lives in its own repository with its own Docker Compose project, data, backups and deployment. No domain names, addresses or secrets are stored here: they come from the server's `.env` files.

Developed with [Claude Code](https://claude.com/claude-code); architecture decisions are made by the author.
