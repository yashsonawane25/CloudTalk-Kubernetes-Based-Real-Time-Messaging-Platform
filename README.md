# CloudTalk — Kubernetes-Based Real-Time Messaging Platform

> **Status:** `Deployment Lab (Unverified)` — Containerized MERN + Socket.io messaging application with Docker Compose, Kubernetes manifests (`k8s/`), `Jenkinsfile`, and `prometheus.yml` (inspected commit `6868151a6e`, `2026-02-23`).

CloudTalk is a containerized 3-tier MERN + Socket.io real-time messaging application packaged with Dockerfiles, `docker-compose.yml`, Kubernetes manifests (`k8s/`), a `Jenkinsfile`, and a `prometheus.yml` scrape configuration for local container and Minikube/Kubernetes deployment practice.

---

## Problem Statement

Modern real-time messaging platforms require low-latency bidirectional communication (WebSockets), stateless API scaling, persistent document storage, and reproducible container/cluster orchestration. This repository packages a full-stack React + Express + Socket.io + MongoDB chat application as a hands-on DevOps deployment lab covering Docker multi-service composition, Nginx reverse proxying, and Kubernetes manifest organization.

---

## Implemented Features vs. Planned / Unverified

| Area | Current State in Repository | Verification Status |
| --- | --- | --- |
| **Frontend UI (React + Vite + TailwindCSS + DaisyUI + Zustand)** | Present in `frontend/` with auth, chat, profile, and theme settings views | Static code & snapshots present; runtime not independently verified |
| **Backend API & WebSockets (Express + Socket.io + Mongoose + JWT + Cloudinary)** | Present in `backend/` listening on `PORT` (configured as `5001`) | Static code present; runtime not independently verified |
| **Containerization (`backend/Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf`)** | Multi-container Docker setup; Nginx serves SPA on port `80` and proxies `/api/` and `/socket.io/` to `backend:5001` | Present; build/runtime not verified in this review |
| **Docker Compose (`docker-compose.yml`)** | Defines local multi-container orchestration | Present; uses upstream `iemafzal/*` image references (customize env values locally) |
| **Kubernetes Manifests (`k8s/`)** | Namespace (`chat-app`), Deployments, Services, MongoDB PV/PVC, Ingress (`chat-yash.com`), and secret manifest template | Present; cluster deployment not independently verified |
| **CI/CD (`Jenkinsfile`)** | Declarative Jenkins pipeline with Workspace Cleanup, Git Checkout, SonarQube scan, and `docker compose up -d --build` | Present; checks out upstream `iemafzalhassan/full-stack_chatApp` (`master`), not this fork |
| **Monitoring (`prometheus.yml`)** | Basic Prometheus scrape config targeting `localhost:9090` and `localhost:80` | Config file only; Prometheus/Grafana services are not wired into `docker-compose.yml` or `k8s/` |
| **Helm / HPA / Cloud EKS-GKE-AKS** | Listed as future goals | Planned / Not implemented |

---

## Architecture

The following diagram reflects the inspected Kubernetes manifests (`k8s/`), Nginx reverse-proxy configuration (`frontend/nginx.conf`), and Express/Socket.io backend (`backend/src/`). Dashed edges indicate planned or unlinked components.

```mermaid
flowchart LR
  User["Browser Client"] -->|"HTTP / WebSocket"| Ing["Kubernetes Ingress (chat-yash.com)"]
  Ing -->|"Path / -> :80"| FE["Frontend Pod (React + Nginx :80)"]
  Ing -->|"Path /api -> :5001"| BE["Backend Pod (Node.js + Express + Socket.io :5001)"]
  FE -->|"/api/ and /socket.io/ proxy"| BE
  BE -->|"Mongoose ODM (:27017)"| DB["MongoDB Pod (PersistentVolumeClaim)"]
  BE -.->|"Image Uploads"| Cloud["Cloudinary API (Optional Env Config)"]
  Prom["prometheus.yml (Standalone Config)"] -.->|"Unwired Scrape Target (:80 / :9090)"| FE
```

---

## Technology Stack

- **Frontend:** React 18, Vite, TailwindCSS, DaisyUI, Zustand, Axios, React Router, Socket.io Client
- **Backend:** Node.js, Express 4, Socket.io 4, Mongoose 8, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `cookie-parser`, Cloudinary SDK
- **Database:** MongoDB
- **Reverse Proxy & Containers:** Nginx, Docker, Docker Compose
- **Orchestration:** Kubernetes (Minikube / Ingress-NGINX)
- **CI/CD & Monitoring Artifacts:** Jenkins (`Jenkinsfile`), SonarQube Scanner, Prometheus (`prometheus.yml`)

---

## Repository Structure

```text
CloudTalk-Kubernetes-Based-Real-Time-Messaging-Platform/
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── controllers/       # auth.controller.js, message.controller.js
│       ├── lib/               # cloudinary.js, db.js, socket.js, utils.js
│       ├── middleware/        # auth.middleware.js
│       ├── models/            # message.model.js, user.model.js
│       ├── routes/            # auth.route.js, message.route.js
│       ├── seeds/             # user.seed.js
│       └── index.js
├── frontend/
│   ├── Dockerfile
│   ├── nginx.conf             # Serves SPA on :80; proxies /api/ and /socket.io/ -> backend:5001
│   ├── package.json
│   ├── public/                # UI screenshots & static assets
│   └── src/                   # React pages, components, Zustand stores
├── k8s/
│   ├── namespace.yml          # Namespace: chat-app
│   ├── backend-deployment.yml # Uses yashsonawane255/chatapp-backend:latest
│   ├── backend-service.yml
│   ├── frontend-deployment.yml# Uses yashsonawane255/chatapp-frontend:latest
│   ├── frontend-service.yml
│   ├── mongodb-deployment.yml
│   ├── mongodb-pv.yml
│   ├── mongodb-pvc.yml
│   ├── mongodb-service.yml
│   └── ingress.yml            # Host: chat-yash.com
├── docker-compose.yml
├── Jenkinsfile
├── prometheus.yml
├── package.json
├── Project Video.mp4
├── LICENSE                    # MIT License (Copyright (c) 2024 Burak)
└── README.md
```

---

## Installation & Configuration

### Prerequisites

- Node.js (v18+ recommended) and npm
- Docker & Docker Compose
- Minikube and `kubectl` (for Kubernetes deployment)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/yashsonawane25/CloudTalk-Kubernetes-Based-Real-Time-Messaging-Platform.git
cd CloudTalk-Kubernetes-Based-Real-Time-Messaging-Platform
```

### 2. Configure Environment Variables (Local / Non-Git)

Create `backend/.env` locally (do **not** commit real secrets):

```env
MONGODB_URI=mongodb://<db-user>:<db-password>@localhost:27017/chatdb?authSource=admin
JWT_SECRET=<generate-a-strong-random-secret>
PORT=5001
NODE_ENV=development
# Optional for avatar/image uploads:
CLOUDINARY_CLOUD_NAME=<your-cloud-name>
CLOUDINARY_API_KEY=<your-api-key>
CLOUDINARY_API_SECRET=<your-api-secret>
```

### 3. Option A — Local Development (Without Containers)

```bash
# Terminal 1: Backend
cd backend
npm install
npm run dev

# Terminal 2: Frontend
cd frontend
npm install
npm run dev
```

### 4. Option B — Docker Compose (Use Local Image Builds & Override Secrets)

> [!WARNING]
> Update `docker-compose.yml` to build from `./backend` and `./frontend` and supply `JWT_SECRET` and MongoDB credentials from an untracked `.env` file before starting containers.

```bash
docker compose up -d --build
# Access via http://localhost (port 80) once frontend/nginx and backend are healthy
```

### 5. Option C — Kubernetes (Minikube)

> [!IMPORTANT]
> Generate fresh local-only Kubernetes `Secret` values out-of-band (instead of using sample manifests or inline credentials) before applying manifests. Enable the Minikube ingress addon if testing `k8s/ingress.yml`.

```bash
minikube start
minikube addons enable ingress

# Apply manifests in dependency order
kubectl apply -f k8s/namespace.yml
# Create chatapp-secrets securely via kubectl instead of committing secrets:
# kubectl -n chat-app create secret generic chatapp-secrets --from-literal=jwt='<strong-secret>'
kubectl apply -f k8s/mongodb-pv.yml -f k8s/mongodb-pvc.yml -f k8s/mongodb-deployment.yml -f k8s/mongodb-service.yml
kubectl apply -f k8s/backend-deployment.yml -f k8s/backend-service.yml
kubectl apply -f k8s/frontend-deployment.yml -f k8s/frontend-service.yml
kubectl apply -f k8s/ingress.yml

kubectl get pods -n chat-app
kubectl get svc -n chat-app
```

---

## Testing & Validation

There are currently no automated backend or frontend unit/integration test suites configured in `package.json` or `backend/package.json` (only `eslint` is configured in `frontend/package.json`). Before claiming a verified deployment, run:

```bash
# Frontend lint & production build check
cd frontend
npm ci
npm run lint
npm run build

# Kubernetes manifest dry-run validation (requires cluster context)
kubectl apply --dry-run=client -f k8s/
```

---

## Existing Screenshots & Demo

Verified media assets present in the repository:

- **Demo Video:** [`Project Video.mp4`](https://raw.githubusercontent.com/yashsonawane25/CloudTalk-Kubernetes-Based-Real-Time-Messaging-Platform/main/Project%20Video.mp4)
- **Login Screen:**

![Login](frontend/public/chatapplogin.png)

- **Chat Interface:**

![Chat](frontend/public/chat.png)

- **Settings Screen:**

![Settings](frontend/public/settings.png)

- **Logout View:**

![Logout](frontend/public/logout.png)

---

## Security Considerations

1. **Secret Management:** Inject `JWT_SECRET`, `MONGODB_URI`, and database credentials out-of-band via untracked `.env` files or Kubernetes `Secret` objects (`kubectl create secret`), rather than committing secret manifests or inline credentials.
2. **Container Image Provenance:** Update `docker-compose.yml` and `k8s/*-deployment.yml` to build from local Dockerfiles or pull immutable, version-tagged images from an owned registry instead of `:latest` or upstream image tags.
3. **CORS & TLS:** Configure `CORS` origin allowlists and enable Ingress TLS before exposing any messaging deployment outside `localhost`.

---

## Troubleshooting

- **API / Socket.io 502 Bad Gateway in Docker or Kubernetes:** Verify the backend service name matches `backend` on port `5001` (as expected by `frontend/nginx.conf` and `k8s/ingress.yml`) and check `kubectl logs -n chat-app deploy/backend-deployment`.
- **Ingress `chat-yash.com` unreachable locally:** Add `<minikube-ip> chat-yash.com` to `/etc/hosts` or run `minikube tunnel` and verify `kubectl get ingress -n chat-app`.
- **MongoDB connection errors:** Ensure `mongodb-pvc` is bound (`kubectl get pvc -n chat-app`) and the credentials in `MONGODB_URI` match the MongoDB container environment.

---

## Known Limitations

- **Jenkinsfile Targets Upstream Repo:** `Jenkinsfile` checks out `https://github.com/iemafzalhassan/full-stack_chatApp.git` (`master` branch) rather than `yashsonawane25/CloudTalk-Kubernetes-Based-Real-Time-Messaging-Platform`, and assumes a Jenkins tool named `sonarqube`.
- **Unwired Monitoring:** `prometheus.yml` is a standalone configuration targeting `localhost:9090` and `localhost:80` and is not deployed by `docker-compose.yml` or `k8s/`.
- **Ingress WebSocket Path:** `k8s/ingress.yml` defines `/` and `/api`, relying on `/` -> Nginx (`frontend:80`) to proxy `/socket.io/` to `backend:5001`. Under `nginx.ingress.kubernetes.io/rewrite-target: /`, test `/api/*` routing carefully so `/api` prefixes are not stripped unexpectedly.
- **Duplicate Repository on Account:** A separate fork (`yashsonawane25/full-stack_chatApp`) also exists on the same GitHub account.

---

## Future Improvements

- Replace `k8s/secrets.yml` and hardcoded credentials with External Secrets / sealed secrets or `.env` templates (`.env.example`).
- Update `Jenkinsfile` to build from this repository, run `npm run lint` / automated tests, scan images with Trivy, and tag/push versioned images.
- Add Kubernetes readiness/liveness probes and resource requests/limits to `k8s/*.yml`.
- Package manifests as a Helm chart and wire Prometheus/Grafana monitoring into Docker Compose / Kubernetes.

---

## Original Contributions & Upstream Attribution / License

- **Upstream Application Attribution:** Built on the MERN + Socket.io chat application [`iemafzalhassan/full-stack_chatApp`](https://github.com/iemafzalhassan/full-stack_chatApp) (originally derived from Burak's chat app tutorial).
- **Portfolio Additions:** Kubernetes manifests (`k8s/`), `Jenkinsfile`, `prometheus.yml`, `Project Video.mp4`, and frontend UI snapshots (`frontend/public/*.png`).
- **License:** MIT License — see [`LICENSE`](LICENSE) (`Copyright (c) 2024 Burak`).
