# NvcLab

Product engineering lab building self-hosted web platforms, ad-free browser games, Telegram ecosystems, and practical developer tooling.

## Live Products

| Product | Link | Description |
| :--- | :--- | :--- |
| **GameHub** | [gamehub.nvclab.com](https://gamehub.nvclab.com) | Ad-free modular browser gaming platform with 14 instant games, real-time WebSocket PvP, cloud saves, and a 4-tier graphics engine |
| **HubSupports** | [hs.nvclab.com/miniapp](https://hs.nvclab.com/miniapp/) | Multi-tenant Telegram support platform combining client support bots, an operator web dashboard, and a Telegram Mini App |

## Public Repositories

- **[NvcLab/nvclab-issues](https://github.com/NvcLab/nvclab-issues)** — Unified public issue tracker for bug reports, feature requests, and GameHub game ideas across all NvcLab products.
- **[NvcLab/docker-skills](https://github.com/NvcLab/docker-skills)** — Modular AI agent skills covering Dockerfiles, multi-stage & Distroless builds, BuildKit caching/secrets, and GitHub Actions CI.

## Core Engineering Stack

- **Backend:** Python, FastAPI, async SQLAlchemy 2, PostgreSQL 17 (`pgvector`), Valkey, WebSockets, aiogram 3
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, `shadcn/ui`, Canvas & SVG rendering
- **Infrastructure:** Declarative Ansible, Docker Compose, GitHub Actions → GHCR, Cloudflare Tunnels, encrypted R2 (`restic`) backups, Tailscale

## Support & Security

- **Bugs & feature requests:** Open an issue in [NvcLab/nvclab-issues](https://github.com/NvcLab/nvclab-issues/issues/new/choose)
- **Direct support:** [@NVCLabSupportBot](https://t.me/NVCLabSupportBot) or `help@nvclab.com`
- **Security disclosures:** Please report vulnerabilities privately via [GitHub Private Vulnerability Reporting](https://github.com/NvcLab/nvclab-issues/security/advisories/new) or `help@nvclab.com`
