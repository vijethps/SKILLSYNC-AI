# SkillSync — AI-Powered Workforce Management Platform

## Overview
SkillSync is an enterprise-grade workforce intelligence platform that leverages AI to optimize team performance, prevent burnout, and drive data-driven HR decisions. The platform provides role-specific dashboards for Admins, Managers, and Employees, enabling seamless project management, real-time collaboration, and intelligent workforce analytics.

## Key Features

### AI Agents (6 Specialized Agents)
1. **Skill Extraction Agent** — Automatically discovers employee skills from task contributions, peer reviews, and work history using NLP and vector embeddings with late chunking
2. **Team Chemistry Agent** — Analyzes collaboration patterns using Neo4j graph data to recommend optimal team compositions based on past performance and peer review scores
3. **Burnout Prediction Agent** — Predicts employee burnout risk using weighted scoring models (simulating ML) based on overtime, workload, productivity trends, and stress indicators
4. **Leave Impact Agent** — Intelligently redistributes tasks when employees take leave, with accept/decline workflow and automatic fallback to next-day postponement
5. **Compensation Intelligence Agent** — Generates promotion, increment, and development recommendations based on performance metrics, peer reviews, and tenure
6. **Organizational Insight Agent** — Detects bottlenecks, overloaded teams, project delays, and dependency risks across the organization

### Role-Based Dashboards
- **Admin Dashboard** — System-wide analytics, user management, department oversight, and compensation approvals
- **Manager Dashboard** — Team burnout monitoring, project health, leave approvals, AI insights, and team chemistry analysis
- **Employee Dashboard** — Personal task board, time tracking, peer reviews, skill graph visualization, and leave requests

### Core Functionality
- **Project Management** — Create projects, assign teams, set milestones, track progress with status updates
- **Kanban Board** — Drag-and-drop task management with real-time status synchronization across all users
- **Task Assignment & Dependencies** — Multi-assignee support, skill-based task tagging, priority levels, and deadline tracking
- **Peer Review System** — 360-degree feedback with scoring across communication, leadership, collaboration, technical skills, and reliability
- **Time Tracking** — Log active/idle/overtime hours with automatic productivity score calculation
- **Leave Management** — Request leaves with AI-powered impact analysis and automated task redistribution workflow
- **Real-Time Notifications** — Socket.IO integration for instant updates on task assignments, leave approvals, burnout alerts, and project changes
- **Skill Graph Visualization** — Interactive D3.js network graph showing employee skills by category with hidden skill discovery

## Technical Architecture

### Frontend
- **Framework:** React 18 with React Router for SPA navigation
- **State Management:** Zustand for auth, notifications, and theme state
- **Data Fetching:** React Query for server state caching and optimistic updates
- **UI/UX:** TailwindCSS with dark mode support, Framer Motion animations, Lucide icons
- **Drag & Drop:** @dnd-kit/core for accessible Kanban board interactions
- **Charts:** Recharts for dashboard analytics, D3.js for skill graph visualization
- **Real-Time:** Socket.IO client for live notifications and task updates

### Backend
- **Runtime:** Node.js with Express.js REST API
- **Authentication:** JWT with refresh tokens, role-based access control (RBAC)
- **Validation:** Joi schemas with custom middleware
- **Logging:** Winston for structured logging with daily rotation
- **Caching:** Node-Cache for session caching and API response optimization
- **Real-Time:** Socket.IO server with room-based broadcasting for projects
- **Rate Limiting:** Express-rate-limit to prevent abuse
- **Security:** Helmet for HTTP headers, CORS configuration, bcrypt for password hashing

### Database Architecture (Multi-Database Design)
1. **PostgreSQL** (Primary Database)
   - Users, roles, departments, projects, tasks, task assignments, milestones
   - Peer reviews, leaves, time logs, workload logs, compensation suggestions
   - Notifications, contributions, AI agent logs
   - Complex joins for analytics queries, JSONB for flexible skill/metadata storage

2. **Neo4j** (Graph Database)
   - Employee collaboration networks (who works with whom)
   - Project participation tracking with weighted edges
   - Team chemistry calculations based on collaboration history
   - Graph queries for finding optimal team combinations

3. **ChromaDB** (Vector Database)
   - Skill embeddings using late chunking technique
   - Task and contribution similarity search
   - Semantic skill matching for team recommendations
   - Context-aware skill extraction from unstructured text

### AI/ML Implementation
- **Burnout Prediction:** Weighted feature scoring model with configurable weights simulating Random Forest logic
- **Skill Extraction:** Regex-based NLP with taxonomic skill classification and embedding storage
- **Team Chemistry:** Composite scoring combining peer review data and Neo4j graph metrics
- **Compensation Intelligence:** Multi-factor analysis with tenure, performance, productivity, and peer scores

## API Architecture
- **RESTful Design** — Resource-based endpoints with proper HTTP verbs
- **Authentication Middleware** — JWT verification with token expiry handling
- **Authorization Middleware** — Role-based guards (employee, manager, admin)
- **Error Handling** — Centralized error handler with structured responses
- **Request Validation** — Schema validation on all write operations

## Deployment & DevOps
- **Dockerfiles** — Containerized frontend (Nginx) and backend (Node.js)
- **Environment Config** — .env-based configuration for multi-environment support
- **Database Migrations** — Automated schema setup with migrate.js
- **Seed Data** — Comprehensive demo dataset with 20+ employees, 12 projects, 50+ tasks

## Performance Optimizations
- **Caching Strategy** — Three-tier cache (session, data, AI results) with TTL management
- **Query Optimization** — Indexed PostgreSQL queries, connection pooling
- **Lazy Loading** — React.lazy for code splitting and route-based chunking
- **Optimistic Updates** — React Query mutations with instant UI feedback
- **Real-Time Throttling** — Socket.IO event debouncing to reduce server load

## Security Features
- **Password Security** — Bcrypt with 12 rounds of salting
- **JWT Strategy** — Short-lived access tokens (7 days) with long-lived refresh tokens (30 days)
- **SQL Injection Prevention** — Parameterized queries throughout
- **XSS Protection** — Helmet middleware, CSP headers
- **CORS Configuration** — Whitelist-based origin control
- **Rate Limiting** — 200 requests per 15-minute window

## Technology Stack Summary
**Frontend:** React, React Router, Zustand, React Query, TailwindCSS, Framer Motion, Socket.IO Client, Recharts, D3.js, @dnd-kit  
**Backend:** Node.js, Express, JWT, Bcrypt, Winston, Socket.IO, Node-Cache, Joi, Helmet, Morgan  
**Databases:** PostgreSQL (pg), Neo4j (neo4j-driver), ChromaDB (chromadb)  
**DevOps:** Docker, Nginx, dotenv

## Project Structure
```
SkillSync/
├── backend/
│   ├── src/
│   │   ├── agents/           # 6 AI agents
│   │   ├── db/               # Database connections & migrations
│   │   ├── middleware/       # Auth, validation, error handling
│   │   ├── routes/           # API endpoints
│   │   ├── socket/           # Socket.IO manager
│   │   ├── utils/            # Cache, logger
│   │   └── server.js         # Express app entry point
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/            # Route pages (dashboards, projects, etc.)
│   │   ├── services/         # API service layer, Socket.IO
│   │   ├── store/            # Zustand stores
│   │   └── App.jsx           # React app entry
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
└── README.md
```

## How to Run

### Prerequisites
- Node.js 16+
- PostgreSQL 14+
- Neo4j 5+ (optional, will run in degraded mode without it)
- ChromaDB (optional, will run in degraded mode without it)

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your database credentials
node src/db/migrate.js
node src/db/seed.js
npm run dev
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

### Access the Application
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

### Demo Credentials
| Role     | Email                  | Password    |
|----------|------------------------|-------------|
| Admin    | admin@skillsync.ai     | Admin@123   |
| Manager  | manager@skillsync.ai   | Manager@123 |
| Employee | alice@skillsync.ai     | Employee@123|

---

## Project Highlights for Resume

**SkillSync — AI-Powered Workforce Management Platform**

Built a full-stack workforce platform using React, Node.js, Express, and PostgreSQL with role-based dashboards for Admin, Manager, and Employee roles. Developed 6 AI agents for burnout prediction, skill extraction, team chemistry, compensation intelligence, and leave impact analysis with real-time Socket.IO notifications. Designed a multi-database architecture with PostgreSQL, Neo4j for collaboration graphs, and ChromaDB for vector embeddings, featuring Kanban task management and peer review workflows.

---

This project demonstrates full-stack expertise with complex state management, real-time features, multi-database architecture, AI/ML integration, and enterprise-level security practices.
