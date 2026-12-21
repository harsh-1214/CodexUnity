<div align="center">

# CodexUnity ⚡💻

**A real-time collaborative code editor, delta-based version control system, and dual-mode sandboxed execution engine built with React 18, TypeScript, Node.js, Socket.IO, BullMQ, Redis, and Docker.**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-Visit_CodexUnity-6366F1?style=for-the-badge)](https://codex-unity-client-five.vercel.app/)

[![React](https://img.shields.io/badge/Frontend-React_v18-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?style=flat-square&logo=node.js)](https://nodejs.org/)
[![Socket.io](https://img.shields.io/badge/Real_Time-Socket.IO-010101?style=flat-square&logo=socket.io)](https://socket.io/)
[![BullMQ](https://img.shields.io/badge/Queue-BullMQ_%2B_Redis-DC382D?style=flat-square&logo=redis)](https://bullmq.io/)
[![Docker](https://img.shields.io/badge/Sandbox-Dockerode_%2B_Alpine-2496ED?style=flat-square&logo=docker)](https://www.docker.com/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb)](https://www.mongodb.com/)

</div>

---

## 📊 Performance & Architecture Benchmarks

| Area | Metric / Impact | Engineering Implementation |
| :--- | :--- | :--- |
| **Version-History Storage** | **95.4% reduction** (`292.4 KB → 13.4 KB` across 50 edits) | Incremental `diff-match-patch` character deltas + 60s base checkpoints in MongoDB |
| **Sandbox Hardening** | **512 MB RAM · 0.5 vCPU · 10 PIDs · Air-gapped** | Ephemeral Alpine Linux containers via `Dockerode` with fork-bomb & network isolation |
| **Execution Throughput** | **Non-blocking Node.js event loop** | Asynchronous **BullMQ + Redis** job queue with `2s → 4s → 8s` exponential backoff |
| **Real-Time Collaboration** | **Multi-session live code sync** | **Monaco Editor** state wired to room-scoped **Socket.IO** channels + IndexedDB offline queue |

---

## 📸 System Architecture

<div align="center">
  <img src="./public/Codexunity_arcitecture.png" alt="CodexUnity System Architecture" width="100%" />
</div>

---

## ✨ Core Features

- **Dual-Mode Sandboxed Code Execution Engine:**
  - **Self-Hosted Container Sandbox (`Dockerode`):** Dynamically provisions ephemeral **Alpine Linux containers** (`gcc`, `node:alpine`, `python`, `openjdk`) constrained to **512 MB RAM**, **0.5 vCPU**, **10 PIDs**, and an **air-gapped network** (`NetworkMode: "none"`), destroying each container immediately post-run.
  - **Cloud PaaS Worker (Live Demo Fallback):** Adapts seamlessly to free PaaS environments (such as Render, where Docker-in-Docker is restricted) via an asynchronous cloud compiler API worker with rate-limit resilience and exponential backoff.
- **Delta-Based Version Control & Checkpointing:** Cuts MongoDB version-history storage by **95.4%** (`292.4 KB` down to `13.4 KB` over 50 edits) using **`diff-match-patch`**—persisting periodic 60-second base snapshots and serializing granular character-level deltas between checkpoints.
- **Real-Time Collaborative Editing:** Synchronizes live edits across concurrent browser sessions by wiring **Monaco Editor** state to room-scoped **Socket.IO** channels with room-level access verification and live participant presence.
- **Offline-First Resilience (`IndexedDB`):** Detects network drops via `online`/`offline` listeners, buffers unsynced code deltas locally in browser **IndexedDB**, and flushes them in chronological order upon reconnection.
- **Context-Aware In-Line Code Discussions:** Highlight code ranges inside **Monaco Editor** to open threaded line-by-line discussions and nested replies with click-to-scroll range decorations.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend UI** | React 18, TypeScript, Vite, Tailwind CSS, Monaco Editor, Resizable Panels |
| **State & Caching** | Redux Toolkit, Redux Persist (Auth State), TanStack React Query (Server State) |
| **Offline & Diff Engine** | Browser IndexedDB API, `diff-match-patch`, `use-debounce` |
| **Real-Time Layer** | Socket.IO (Room-Scoped Channels & Dedicated WebSocket Server) |
| **Core Backend** | Node.js, Express.js, Mongoose (MongoDB), JWT, Bcrypt |
| **Job Queue & Workers** | BullMQ, Redis (Upstash / Self-Hosted), Isolated Background Workers |
| **Execution & DevOps** | Docker Engine, Dockerode (Hardened Alpine Containers), Vercel, Render |

---

## 🧠 Engineering Challenges & Solutions

### 1. Cutting Version-History Storage by 95.4% with Delta Serialization & Offline Sync
- **Challenge:** Persisting full source-code snapshots to MongoDB on every edit caused rapid storage bloat (`292.4 KB` over just 50 revisions), while intermittent network drops risked losing in-progress edits.
- **Solution:** Implemented **Event Sourcing with Periodic Checkpointing** using `diff-match-patch`. The editor captures a full base snapshot every 60 seconds and serializes compact character-level patches after 1-second debounced intervals—shrinking storage across 50 edits to **`13.4 KB` (a 95.4% reduction)**. When offline, deltas queue inside **IndexedDB** and replay sequentially once connectivity returns.

### 2. Hardened Container Sandboxing & Dual-Mode PaaS Execution
- **Challenge:** Executing untrusted user code on a host server exposes the system to fork bombs, memory exhaustion, and outbound network abuse, while free cloud PaaS hosts (like Render) block Docker-in-Docker daemons.
- **Solution:** Built a decoupled **BullMQ** worker supporting two interchangeable execution modes without altering core Express routes:
  - **Hardened Dockerode Mode:** Spawns single-use Alpine containers locked down to **512 MB RAM**, **0.5 vCPU**, **10 PIDs** (mitigating fork bombs), and **air-gapped networking** (`NetworkMode: "none"`), tearing down the container immediately after execution.
  - **Cloud Compiler Fallback Mode:** Routes jobs to a remote compiler worker governed by **BullMQ exponential backoff** (`2s → 4s → 8s`) and tiered error handling (`UnrecoverableError` for `4xx` vs. automatic retries for `429`/`5xx`).

### 3. Non-Blocking Compilation Pipeline & Multi-User Monaco Sync
- **Challenge:** Concurrent C++/Java compilations block the single-threaded Node.js event loop, while simultaneous multi-user edits require conflict-safe room broadcasting.
- **Solution:** Offloaded code execution from the REST API onto **BullMQ + Redis** queues—returning a `jobId` immediately while background workers process runs asynchronously—and wired **Monaco Editor** change events to room-scoped **Socket.IO** channels for low-latency collaborative editing.

---

## 🚀 Getting Started Locally

### 1. Prerequisites
- **Node.js:** `v18.x` or higher
- **MongoDB:** Local instance or MongoDB Atlas URI
- **Redis Server:** Running locally or via Docker (`docker run -d -p 6379:6379 --name codex-redis redis`)
- **Docker Engine / Desktop:** Required when running in local `Dockerode` sandbox mode

### 2. Installation & Setup

```bash
# Clone the repository
git clone [https://github.com/harsh-1214/CodexUnity.git](https://github.com/harsh-1214/CodexUnity.git)
cd CodexUnity

# Install client and server dependencies
cd client && npm install
cd ../server && npm install
```

### 3. Environment Variables
Create a `.env` file inside the `server` directory:

```env
PORT=5000
MONGO_URI="mongodb+srv://<user>:<password>@cluster.mongodb.net/codexunity"
JWT_SECRET="your_jwt_secret"

REDIS_URL="redis://127.0.0.1:6379"
EXECUTION_MODE="docker" # Use "docker" locally or "cloud" for PaaS fallback
CLIENT_URL="http://localhost:5173"
```

### 4. Run the Application

```bash
# Terminal 1: Start Express API, Socket.IO server & BullMQ worker
cd server
npm run dev

# Terminal 2: Start React + Vite frontend
cd client
npm run dev
```
