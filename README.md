# 💻 BitBoard — Real-Time Code Collaboration Platform

A collaborative workspace built for agile software teams — featuring a **VS Code-like in-browser code editor**, Kanban task boards, sprint planning, **Neo4j-powered team graph visualizations**, live notifications via Redis Streams, and comprehensive audit trails.

---

## ✨ Features

- 💻 **Real-Time Code Editor** — Monaco Editor (the engine behind VS Code) embedded in the browser with live multi-user code sync via Socket.io
- 🗃️ **Kanban Task Boards** — drag-and-drop task management with `@hello-pangea/dnd`
- 🏃 **Sprint & Project Planning** — agile sprint management and project tracking
- 🕸️ **Team Graph Visualizations** — interactive force-directed graphs powered by **Neo4j** and `react-force-graph-2d`, showing team relationships and dependencies
- 🔔 **Live Notifications** — real-time push notifications via **Redis Streams** with consumer group pattern for reliable delivery + Socket.io broadcast
- 📋 **Audit Trails** — full activity history for workspace actions
- 📊 **Analytics Dashboard** — project metrics and charts via Recharts
- 🌙 **Dark / Light Mode** — theme switching via next-themes
- 📸 **Export / Screenshot** — capture board state via html2canvas

---

## 🏗️ Architecture

```
apps/
├── frontend/                    # React 18 + Vite SPA
└── backend/
    └── notification-service/    # Redis Streams → Socket.io (port 4000)
```

### Real-Time Notification Flow

```
Any Service → Redis Stream (XADD)
                    ↓
        notification-service
        (XREADGROUP consumer group)
                    ↓
           Socket.io broadcast
                    ↓
           React frontend (live update)
```

Redis consumer groups ensure **at-least-once delivery** — if the service crashes mid-processing, unacknowledged messages are redelivered on restart.

---

## 🛠️ Tech Stack

### Frontend
![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

| Library | Purpose |
|---------|---------|
| React 18 + Vite | Frontend framework & build tool |
| **@monaco-editor/react** | VS Code-like in-browser code editor |
| **react-force-graph-2d** | Interactive Neo4j graph visualizations |
| @hello-pangea/dnd | Drag-and-drop Kanban boards |
| Socket.io-client | Real-time code sync & notifications |
| Redux Toolkit + Recoil | Global & component-level state |
| React Router DOM v7 | Client-side routing |
| Recharts | Analytics & sprint charts |
| next-themes | Dark/light mode |
| html2canvas | Board screenshot & export |
| Tailwind CSS v3 | Utility-first styling |

### Backend & Infrastructure
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

| Technology | Purpose |
|------------|---------|
| Node.js + Express | REST API services |
| **Redis 7 Streams** | Reliable async message queue (XREADGROUP consumer groups) |
| Socket.io | WebSocket real-time communication |
| **MongoDB** | Primary data store (tasks, projects, users) |
| **Neo4j** | Graph database for team relationships & visualizations |
| Docker Compose | Container orchestration |
| ioredis | Redis client with stream support |

---

## 🕸️ Why Neo4j?

Team relationships, project dependencies, and sprint connections are inherently graph-shaped data. Neo4j stores these as native graph nodes and edges, enabling queries like:

- *"Who collaborates most with whom?"*
- *"Which tasks are blocking other tasks?"*
- *"What is the shortest dependency path between two features?"*

The results are rendered as interactive force-directed graphs using `react-force-graph-2d`.

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- Docker & Docker Compose
- MongoDB instance
- Neo4j instance (local or AuraDB)

### Run with Docker

```bash
# Clone the repository
git clone https://github.com/mbilalhussain15/BitBoard-Real-Time-Code-Collaboration.git
cd BitBoard-Real-Time-Code-Collaboration

# Start Redis + notification service
docker-compose up --build
```

### Run Frontend

```bash
cd apps/frontend
npm install
npm run dev
```

Frontend runs at **http://localhost:5173**
Notification service runs at **http://localhost:4000**

---

## 📄 License

MIT © [Bilal Hussain](https://github.com/mbilalhussain15)
