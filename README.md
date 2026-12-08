# TTLOCK Dashboard

A modern web application for **real-time monitoring, hardware telemetry, and fleet operations** of TTLOCK Smart Locks and WiFi Gateways. Features real-time lockbox statuses, unlock logs, interactive gateway topology mapping, offline passcode generation, remote unlocking, and client-side hardware diagnostics PDF export.

[![Version](https://img.shields.io/badge/Version-1.4.0-emerald.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](docker-compose.yml)
[![GHCR Backend](https://img.shields.io/badge/GHCR-Backend-2088FF?logo=github&logoColor=white)](https://github.com/helmipradita/ttlock-dashboard/pkgs/container/ttlock-backend)
[![GHCR Web](https://img.shields.io/badge/GHCR-Web--Nginx-2088FF?logo=github&logoColor=white)](https://github.com/helmipradita/ttlock-dashboard/pkgs/container/ttlock-web-nginx)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](web/)
[![Express](https://img.shields.io/badge/Express.js-Backend-black?logo=express)](backend/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x%20%7C%206.x-3178C6?logo=typescript&logoColor=white)](web/tsconfig.json)

---

## 📑 Table of Contents

- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Quick Start Guide](#-quick-start-guide)
- [Detailed Documentation](#-detailed-documentation)
- [API Endpoints](#-api-endpoints)
- [License](#-license)

---

## ✨ Key Features

- 🔑 **Offline One-Time Passcode**: Instantly generate 6-hour temporary PINs using TTLOCK's algorithmic time-sync architecture without requiring gateway internet connectivity.
- 🔓 **Remote Unlock**: Execute remote unlocks instantly via connected online WiFi Gateways.
- 📄 **Hardware Diagnostics PDF Export**: Export comprehensive A4 hardware telemetry reports with one click using `jspdf` (lazy-loaded). Highlights offline gateways, weak signal rankings (< -85 dBm), low batteries, and unlinked units.
- 📡 **Live Signal Telemetry & Stale Detection**: Real-time RSSI signal quality mapping per lockbox. Automatically transitions to `GW Offline` / `GW Down` if the gateway disconnects. Telemetry snapshots older than 15 minutes display an amber clock icon with timestamp tooltips.
- 🚦 **Fleet Triage Filters**: Fast-filter lockbox inventories by operational criteria: *All*, *Needs Attention*, *Weak Signal*, *No Gateway*, *Battery ≤ 20%*, and *Connected*.
- 🌐 **Interactive Gateway Topology**: Dynamic Canvas graph illustrating Gateway $\leftrightarrow$ Lockbox relationships with live/offline edge animations, RSSI indicators, and interactive pan/zoom/drag controls.
- 🔍 **Smart Autocomplete Search**: High-speed lock lookup powered by a lightweight `/api/locks` endpoint, keyboard shortcuts (`/` or `Ctrl+K`), and matching across Lock ID, Name, and Alias.
- 🌓 **Dark & Light Themes**: Auto-detects system OS theme preferences with a manual switcher persisted in `localStorage`.
- ⚡ **Fail-Fast Configuration**: Strict startup validation for `TTLOCK_*` environment credentials to prevent silent background failures.
- 🔄 **Autonomous Token Lifecycle**: Automated OAuth2 token refresh 24 hours prior to expiration with zero manual intervention.

---

## 📐 System Architecture

```mermaid
graph TB
    subgraph Client["Browser / Client"]
        UI["React 19 SPA (Vite + TypeScript)"]
        Theme["Theme Manager (Dark / Light)"]
        PdfGen["PDF Telemetry Generator (jsPDF)"]
        UI --- Theme
        UI --- PdfGen
    end

    subgraph Docker["Docker Host (Port 5757)"]
        Nginx["Nginx Reverse Proxy & Static Server (:80)"]
        Backend["Express.js API Service (:80)<br/>Fail-Fast Config (backend/.env)"]
        Nginx -->|"/api/* (http://backend)"| Backend
        Nginx -->|"Static Build"| UI
    end

    subgraph External["Cloud Provider"]
        TTLock["TTLOCK Open Platform API v3"]
        Backend -->|"OAuth2 HTTPS"| TTLock
    end
```

For comprehensive data flow diagrams, sequence flows, and component hierarchies, refer to the [Architecture Documentation](docs/ARCHITECTURE.md).

---

## 🚀 Quick Start Guide

Choose the method that best matches your workflow:

### 📦 Option 1: Run Pre-Built Container Images (No Source Clone Required)

Ideal for operators running the dashboard directly on local workstations or production servers.

1. Create a `docker-compose.yml` file in any directory (you can pin `:v1.4.0` or use `:latest`):
   ```yaml
   services:
     backend:
       container_name: ttlock-backend
       image: ghcr.io/helmipradita/ttlock-backend:v1.4.0 # or :latest
       environment:
         - TTLOCK_CLIENT_ID=your_client_id
         - TTLOCK_CLIENT_SECRET=your_client_secret
         - TTLOCK_USERNAME=your_ttlock_email@example.com
         - TTLOCK_PASSWORD_MD5=your_md5_password
         - TTLOCK_API_BASE_URL=https://api.sciener.com
       volumes:
         - ./data:/app/data
       restart: unless-stopped

     web:
       container_name: ttlock-web
       image: ghcr.io/helmipradita/ttlock-web-nginx:v1.4.0 # or :latest
       ports:
         - "5757:80"
       depends_on:
         - backend
       restart: unless-stopped
   ```

2. Start the containers:
   ```bash
   docker compose up -d
   ```

3. Access the dashboard in your browser at **`http://localhost:5757`**.
   *(To use a different port, change `"5757:80"` to e.g. `"8080:80"`).*

---

### 💻 Option 2: Run from Source Code (Clone Repository with Makefile)

Ideal for developers customizing or extending the codebase.

```bash
# 1. Clone repository
git clone https://github.com/helmipradita/ttlock-dashboard.git
cd ttlock-dashboard

# 2. Setup environment configuration
make setup
# Populate TTLOCK_CLIENT_ID, TTLOCK_CLIENT_SECRET, TTLOCK_USERNAME, TTLOCK_PASSWORD_MD5 in backend/.env

# 3. Launch application services
make up

# Or use standard docker compose (requires --env-file for WEB_PORT):
# docker compose --env-file backend/.env up -d --build

# 4. Open dashboard
# http://localhost:5757
```

> **Tip — Changing Host Port:** The web dashboard defaults to port `5757` (`http://localhost:5757`). To use another host port, update `WEB_PORT` in `backend/.env` (e.g. `WEB_PORT=8080`).

> **Makefile Shortcuts:** Use `make help` to inspect available automation targets (`make up`, `make down`, `make logs`, `make rebuild`, `make test`). You **do not need** to execute `npm run build` locally on the host; Docker handles compilation via multi-stage builds.

---

## 📚 Detailed Documentation

Detailed operational guides and technical specifications are available in the `docs/` directory:

| Document | Description |
|---|---|
| 📐 [**System Architecture**](docs/ARCHITECTURE.md) | Module interactions, sequence flows for passcodes and telemetry, and container topology. |
| 🛠️ [**Tech Stack Specifications**](docs/TECH_STACK.md) | In-depth breakdown of frontend, backend, PDF reporting, and third-party libraries. |
| 🔌 [**API Reference**](docs/API_REFERENCE.md) | Internal REST API schemas, request/response contracts, and TTLOCK error mappings. |
| 🚀 [**Deployment Guide**](docs/DEPLOYMENT.md) | Environment configuration, container memory allocations, and troubleshooting checklists. |
| 📋 [**Changelog**](CHANGELOG.md) | Release history, feature additions, and bug fixes per version. |

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/auth/status` | Verify active TTLOCK OAuth2 token authentication status |
| `GET` | `/api/locks/enriched` | Retrieve all lockboxes enriched with real-time `lastOpen`, RSSI, and gateway status |
| `GET` | `/api/locks` | Fast lightweight lockbox query for search autocomplete |
| `GET` | `/api/locks/:lockId` | Retrieve technical specifications for a single lockbox |
| `GET` | `/api/locks/:lockId/records` | Retrieve paginated unlock record history |
| `GET` | `/api/locks/:lockId/gateway` | Retrieve connected gateway details and signal strength |
| `POST` | `/api/locks/:lockId/passcode` | **Generate passcode (One-Time 6h, Permanent, or Timed via `type`)** |
| `GET` | `/api/locks/:lockId/passcodes` | Retrieve stored passcodes for a lock |
| `DELETE` | `/api/locks/:lockId/passcodes/:passcodeId` | Delete a stored passcode (`DELETE` via TTLOCK API & SQLite) |
| `POST` | `/api/locks/:lockId/unlock` | **Dispatch remote unlock command via connected WiFi Gateway** |
| `GET` | `/api/gateways` | Retrieve list of all registered gateways |
| `GET` | `/api/gateways/:gatewayId/topology` | Retrieve Gateway $\leftrightarrow$ Lockbox topology (cached for 30 seconds) |
| `GET` | `/api/gateways/:gatewayId/live` | Targeted single-gateway live polling (60s loop with SQLite deduplication) |
| `POST` | `/api/telemetry/snapshot` | Save immediate fleet telemetry snapshot to persistent SQLite database |
| `GET` | `/api/telemetry/fluctuations` | Aggregated historical signal variance analytics ($\Delta\text{ RSSI}$) |
| `GET` | `/api/telemetry/timeline` | Chronological timeseries snapshots filtered by gateway and date |
| `GET` | `/api/telemetry/history` | Retrieve paginated SQLite telemetry history for a lock or gateway |
| `GET` | `/api/telemetry/export` | Export raw SQLite historical snapshots to CSV (supports ?gatewayId & ?date) |

---

## 📄 License

This project is open-source software licensed under the [**MIT License**](LICENSE).

Copyright (c) 2026 Helmi Pradita.
