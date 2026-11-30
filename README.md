# AI Interview Platform

A real-time, voice-first AI technical mock interview platform powered by the **Google Gemini Live API**, **WebSockets**, **Monaco Editor**, and **PostgreSQL**. Candidates can practice live spoken **Data Structures & Algorithms (DSA)** and **Low-Level Design (LLD)** interviews with an AI interviewer that listens, speaks, and observes ambient code changes in real time.

---

## Features

- **Real-Time Voice Interviews:** Bidirectional audio streaming over WebSockets (`ws`) using the Gemini Live API (`gemini-3.8-live`) with 16 kHz PCM microphone input and 24 kHz PCM audio playback, including barge-in/interruption support.
- **Interview Tracks:**
  - **DSA (`dsa`):** Algorithmic problem solving, verbal approach & Big-O complexity discussion before coding, and progressive Socratic hints.
  - **LLD (`lld`):** Requirements gathering, domain modeling, SOLID principles, concurrency, and extensible class design.
- **Multi-Language Monaco Editor:** Supports **C++**, **Python**, **Java**, and **JavaScript** with syntax highlighting and ambient `<editor_snapshot>` context sent to the interviewer.
- **Authentication:** Username/password signup and login backed by **PostgreSQL 16**, `bcryptjs` password hashing, and HTTP-only **JWT** cookies (`token`) verified on both REST endpoints and WebSocket upgrades.
- **Observability & Monitoring:** Exposes Prometheus metrics (`/metrics`) and a health check (`/health`), monitored via **Prometheus**, **Node Exporter**, and **Grafana**.

---

## Production Architecture

The platform is hosted on **AWS** inside a dedicated VPC (`interview-platform-vpc`, `10.0.0.0/16`) with segmented Security Groups (`app-sg`, `jenkins-sg`, `monitoring-sg`), automated CI/CD via **Jenkins** and **Docker Hub**, and observability via **Prometheus + Grafana**.

```mermaid
flowchart TB
    User["Users / Browser"]
    DuckDNS["DuckDNS (int-ai.duckdns.org)"]
    Internet["Internet"]
    IGW["AWS Internet Gateway"]
    Git["Git Repository"]
    DockerHub["Docker Hub Registry"]

    subgraph VPC["AWS VPC - interview-platform-vpc (10.0.0.0/16)"]
        SG["Security Groups: app-sg, jenkins-sg, monitoring-sg"]

        subgraph Subnet["Public Subnet (10.0.1.0/24 - intended)"]
            subgraph AppEC2["Application EC2"]
                AppNginx["Nginx (HTTP -> HTTPS, TLS)"]
                React["React Frontend (Static SPA)"]
                Backend["Node.js / Express (REST API + WebSockets :8080)"]
                Postgres["PostgreSQL 16 (Docker Container)"]
                AppNodeExp["Node Exporter :9100"]

                AppNginx -->|"Static /"| React
                AppNginx -->|"/api/, /ws, /health"| Backend
                Backend --> Postgres
            end

            subgraph JenkinsEC2["Jenkins EC2"]
                Jenkins["Jenkins CI/CD"]
                JenkinsNodeExp["Node Exporter :9100"]
            end

            subgraph MonitoringEC2["Monitoring EC2"]
                Grafana["Grafana :3000"]
                Prometheus["Prometheus"]
                Grafana --> Prometheus
            end
        end
    end

    User -->|"HTTPS"| DuckDNS --> Internet --> IGW --> AppNginx
    User -.->|"Dashboard :3000"| Grafana

    Git -->|"SCM Checkout"| Jenkins
    Jenkins -->|"Docker Build and Push"| DockerHub
    DockerHub -->|"SSH: docker compose pull"| AppNginx

    Prometheus -->|"Scrape host metrics"| AppNodeExp
    Prometheus -->|"Scrape /metrics"| Backend
    Prometheus -->|"Scrape host metrics"| JenkinsNodeExp
```

### Infrastructure Breakdown

| Component | Role |
| :--- | :--- |
| **DuckDNS + Let's Encrypt** | Maps `int-ai.duckdns.org` to the Application EC2 with TLS termination in Nginx. |
| **Application EC2** | Runs Docker Compose with **Nginx + React SPA** (`:80` / `:443`), **Node.js/Express** (`:8080`), **PostgreSQL 16**, and **Node Exporter** (`:9100`). |
| **Jenkins EC2** | Pulls from Git, builds backend and frontend Docker images tagged with the 7-char commit SHA, pushes to Docker Hub (`ri5u/ai-interview-*`), and deploys to Application EC2 over SSH. |
| **Monitoring EC2** | Runs **Prometheus** (scraping `/metrics` from the backend and `:9100` from Node Exporters) and **Grafana** (`:3000`). |

---

## Tech Stack

- **Frontend:** React 19, Vite 8, `@monaco-editor/react`, Web Audio API (`AudioWorklet`), Nginx (multi-stage Docker build)
- **Backend:** Node.js 20, Express 5, `ws` (WebSocketServer), `@google/genai` (`gemini-3.8-live`), `pg`, `jsonwebtoken`, `bcryptjs`, `prom-client`
- **Database:** PostgreSQL 16 (`postgres:16-alpine`)
- **DevOps & Monitoring:** Docker, Docker Compose, Jenkins, Docker Hub, Prometheus, Grafana, Node Exporter

---

## Project Structure

```text
ai-interview-platform/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   └── authController.js   # Signup, login, session check, logout
│   │   ├── routes/
│   │   │   └── authRoutes.js       # /api/auth/* routes
│   │   ├── db.js                   # PostgreSQL pool & users table initialization
│   │   └── metrics.js              # Prometheus metrics registry & custom metrics
│   ├── Dockerfile
│   ├── package.json
│   └── server.js                   # Express app, WebSocket upgrade & Gemini Live relay
├── frontend/
│   ├── public/
│   │   └── audio-processor.js      # AudioWorklet for 16 kHz PCM capture
│   ├── src/
│   │   ├── components/
│   │   │   ├── AuthDialog.jsx      # Login / Signup modal
│   │   │   ├── LanguageSelector.jsx
│   │   │   └── TrackSelector.jsx
│   │   └── App.jsx                 # Main interview UI, Monaco Editor & audio playback
│   ├── Dockerfile                  # Multi-stage build (Vite -> Nginx)
│   ├── nginx.conf                  # TLS termination, SPA routing, /api & /ws proxies
│   └── package.json
├── docker-compose.yaml             # Orchestrates db, backend, and frontend
└── Jenkinsfile                     # CI/CD pipeline (build, push, SSH deploy)
```

---

## Environment Variables

Create a `.env` file in the repository root for Docker Compose and backend configuration:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | Google Gemini API key for Live API sessions | `your_gemini_api_key` |
| `JWT_SECRET` | Secret key used to sign JWT auth cookies | `your_jwt_secret` |
| `DB_USER` | PostgreSQL username | `postgres` |
| `DB_PASSWORD` | PostgreSQL password | `postgres` |
| `DB_NAME` | PostgreSQL database name | `interview_db` |
| `ALLOWED_ORIGIN` | Allowed origin for WebSocket upgrades in production | `https://int-ai.duckdns.org` |

For local frontend development without Nginx, `frontend/.env.development` configures:

```env
VITE_API_URL=http://localhost:8080
VITE_WS_URL=ws://localhost:8080
```

---

## Getting Started

### Option 1: Local Development

1. **Start PostgreSQL** (ensure a local PostgreSQL instance is running and matches your `.env` credentials, or start only the `db` service with Docker Compose):
   ```bash
   docker compose up -d db
   ```

2. **Start the Backend:**
   ```bash
   cd backend
   npm install
   npm run dev
   ```
   The backend listens on `http://localhost:8080` and automatically creates the `users` table on startup.

3. **Start the Frontend:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

### Option 2: Docker Compose

> **Note:** `frontend/nginx.conf` is configured for TLS termination at `/etc/letsencrypt/live/int-ai.duckdns.org/`. Ensure the Let's Encrypt certificates are mounted or adjust `nginx.conf` for plain HTTP when running outside the production host.

```bash
docker compose up -d --build
```

---

## API & Observability Endpoints

| Endpoint | Method / Protocol | Description |
| :--- | :--- | :--- |
| `/api/auth/signup` | `POST` | Register a new user and set an HTTP-only `token` cookie |
| `/api/auth/login` | `POST` | Authenticate an existing user and set an HTTP-only `token` cookie |
| `/api/auth/me` | `GET` | Return the currently authenticated user from the `token` cookie |
| `/api/auth/logout` | `POST` | Clear the `token` cookie |
| `/ws` | `WebSocket` | Authenticated real-time audio & editor snapshot relay to Gemini Live |
| `/health` | `GET` | Returns `200 OK` with `{ "status": "ok", "uptime": ... }` |
| `/metrics` | `GET` | Exposes Prometheus metrics (`prom-client` default metrics, `interview_sessions_active_total`, and `gemini_audio_chunks_relayed_total`) |

---

## CI/CD Pipeline (`Jenkinsfile`)

Every pipeline run performs the following stages:

1. **Checkout:** Pulls the latest source from the Git repository.
2. **Build Docker Images:** Builds `ri5u/ai-interview-backend:${GIT_COMMIT[0..6]}` and `ri5u/ai-interview-frontend:${GIT_COMMIT[0..6]}`.
3. **Push to Docker Hub:** Authenticates using Jenkins credentials (`dockerhub-creds`) and pushes both tagged images.
4. **Deploy to Application EC2:** Connects over SSH (`app-ec2-ssh`) to the Application EC2, updates `IMAGE_TAG` in `~/app/.env`, runs `docker compose pull && docker compose up -d`, and verifies `http://localhost:8080/health`.
5. **Post:** Prunes dangling Docker images on the Jenkins node (`docker image prune -f`).
