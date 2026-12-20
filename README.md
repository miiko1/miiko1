# Miiko

I run a homelab the way you'd run a small production environment: declarative stacks, health-checked services, real backups, documented rollbacks.

- **Platform** — Proxmox VE, Docker / Compose, Caddy as the single reverse proxy, Synology NAS for storage
- **Services** — Gitea (git), Keycloak (SSO), Immich (photos), Outline + Logseq (notes), Jellyfin + arr stack (media), Uptime Kuma, Wazuh (SIEM)
- **Local AI** — LLM inference on AMD hardware via ROCm; no cloud APIs in the loop
- **Writing** — build notes and post-mortems at [home.miikonet.net](https://home.miikonet.net)

## Selected work

| Repository | What it is |
| --- | --- |
| [docker-compose-best-practices](https://github.com/miiko1/docker-compose-best-practices) | Reusable Compose v2 template and the conventions every stack here follows |
| [arr-stack](https://github.com/miiko1/arr-stack) | Media automation: Prowlarr, Radarr, Sonarr, Jellyfin, Seerr |
| [wazuh](https://github.com/miiko1/wazuh) | Single-node Wazuh SIEM — manager, indexer, dashboard, TLS between components |
| [tirreno](https://github.com/miiko1/tirreno) | Open-source threat detection framework on PostgreSQL |
| [Documentation-best-practices-for-GitHub-and-Gitea](https://github.com/miiko1/Documentation-best-practices-for-GitHub-and-Gitea) | Repo documentation that renders correctly on both forgehosts |
| [kali](https://github.com/miiko1/kali) | Minimal, persistent Kali container for security testing |

## How I operate

- One `compose.yaml` per service, pinned image tags, health checks on everything long-running.
- Backups and a rollback path before any change; snapshots over hope.
- Every stack ships a README detailed enough to rebuild it from a clean machine.