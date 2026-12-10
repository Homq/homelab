# Homelab

A self-hosted, privacy-focused homelab running on a single mini PC. The goal: DNS queries, files and passwords live on hardware I own, no third-party clouds. It serves my household and is also my main learning project for system administration and networking.

All services run in Docker Compose. This repository contains the sanitized configuration: real secrets, domains and addresses are kept in local `.env` files that are never committed.

## Hardware

| Component | Details |
|---|---|
| Server | Beelink mini PC, Intel N100, 16 GB RAM |
| Storage | 512 GB NVMe (OS + containers), 240 GB SATA SSD (Nextcloud data) |
| OS | Ubuntu Server |
| Router | FRITZ!Box 7530 AX |

## Services

| Service | Purpose |
|---|---|
| **Pi-hole + Unbound** | Network-wide ad/tracker blocking with fully recursive DNS. No third-party upstream resolvers. |
| **Nginx Proxy Manager** | Reverse proxy with a wildcard Let's Encrypt certificate, issued via DNS-01 challenge |
| **Vaultwarden** | Self-hosted Bitwarden-compatible password manager. Signups disabled, SMTP via authenticated relay (SPF/DKIM/DMARC). |
| **Nextcloud + MariaDB** | File storage and sync |
| **Gluetun + Tailscale** | Proton VPN client with a Tailscale exit node running inside its network namespace (see below) |
| **Forgejo** | Self-hosted Git server |
| **Wocheneinkauf** | Shared household shopping list server |

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        L[Laptop / PC]
        P[Phone]
    end

    subgraph Server["Mini PC (Docker)"]
        NPM[Nginx Proxy Manager]
        PH[Pi-hole]
        UB[Unbound]
        APPS[Vaultwarden / Nextcloud /<br/>Forgejo / Wocheneinkauf]
        TS[Tailscale exit node]
        GL[Gluetun]
    end

    L -- Tailscale --> NPM
    P -- Tailscale --> NPM
    NPM --> APPS
    L -- DNS --> PH
    PH --> UB
    UB -- recursive --> ROOT[(Root DNS servers)]
    P -- exit node --> TS
    TS --> GL
    GL -- WireGuard --> VPN[(Proton VPN)]
```

### Highlights

- **Recursive DNS:** Unbound resolves queries directly from the root servers, no single upstream provider sees the full browsing history. Verified with `dig +trace` and DNS leak tests.
- **VPN exit node with one VPN slot:** the Tailscale container runs inside Gluetun's network namespace (`network_mode: "service:gluetun"`). A phone using it as exit node gets Pi-hole filtering and Proton VPN IP masking at once, while using only one VPN connection.
- **Remote access via Tailscale.** Admin interfaces are not exposed to the public internet.
- **Backups:** daily encrypted Restic backups, off-site to Backblaze B2 nightly and to a rotated external drive monthly.
- **Hardening:** fail2ban jails for SSH, Vaultwarden and Nginx Proxy Manager.

## Repository structure

```
services/
├── forgejo/        (in progress)
├── gluetun/
├── nextcloud/
├── nginx-proxy-manager/
├── pihole/
│   └── unbound.conf.d/
├── vaultwarden/
└── wocheneinkauf/
```

Each folder contains a `docker-compose.yml` and, where needed, a `.env.example` listing the required variables with placeholder values.

## Usage

```bash
cd services/vaultwarden
cp .env.example .env
chmod 600 .env
nano .env                       # fill in real values
docker compose config           # check that all variables resolve
docker compose up -d
```

Most services share a Docker network called `homelab`, created once with:

```bash
docker network create homelab
```

## Secrets handling

- Compose files only reference secrets as `${VARIABLES}`; values live in per-service `.env` files with `chmod 600`.
- A `.gitignore` blocks `.env` files, keys, certificates, database dumps and runtime data as a safety net.
- Domains and LAN addresses are also variables, so the configs work as reusable templates.
