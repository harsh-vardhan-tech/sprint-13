# TaskMatrix — Agile Project Management Platform

**Capstone Track:** Fullstack Developer  
**Repository:** `prodesk-capstone-taskmatrix`  
**Owner:** Harsh Vardhan (`PDIT-INT-1260`)

---

## 1. High-Level Overview

**TaskMatrix** is an agile project and sprint management workspace built for software teams. It replaces scattered spreadsheets and manual status check-ins with a role-based Kanban board, task assignment, priority tagging, deadline monitoring, and a live project activity feed.

This repository contains the **Sprint 13 Architectural Blueprint** (PRD, Wireframes, Database ERD, System Architecture, and Prompt Log) ahead of MVP implementation in Sprint 14.

---

## 2. Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend Framework** | Next.js 14 (App Router) + TypeScript | SSR/CSR pages, layouts, and route handlers |
| **Styling & UI Kit** | Tailwind CSS + Shadcn UI | Responsive desktop & mobile component system |
| **Backend / API** | Next.js Route Handlers + Zod | Validated REST endpoints & role-based access middleware |
| **Database** | MongoDB Atlas + Mongoose | Persistent document storage across 4 normalized collections |
| **Auth & Security** | JWT HTTP-only Session Cookies + bcrypt | Role-based access control (`ADMIN` / `MEMBER`) |
| **Scheduled Jobs** | Vercel Cron (`/api/cron/deadlines`) | Daily deadline checks for overdue and upcoming tasks |
| **AI (Sprint 16)** | Google Gemini API | Task summary & subtask suggestions |
| **Deployment** | Vercel (Hobby Free Tier) | Unified hosting for UI, API routes, and cron triggers |

---

## 3. Prioritized Core Features

### P0 — Mandatory MVP (Sprint 14)
- **Authentication & Role Management:** Register/login with hashed passwords (`bcrypt`) and `ADMIN` vs `MEMBER` permissions.
- **Project Workspaces:** Create projects with a short key (e.g., `TM`), invite members, and switch active workspaces.
- **Kanban Task Board:** Create, read, update, and soft/hard delete tasks across 4 columns (`TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`).

### P1 — Full CRUD & Workflow Polish (Sprint 15)
- **Drag-and-Drop Column Ordering:** Persist column transitions and card `order` atomically via `PATCH /api/tasks/[id]/move`.
- **Priority Tagging & Filtering:** Filter tasks by priority (`LOW`, `MEDIUM`, `HIGH`), assignee, and search query.
- **Activity Feed:** Automatically record `activity_logs` entries whenever tasks are created, assigned, or moved.
- **Deadline Cron Job:** Flag overdue tasks (`dueDate < now` and `status !== DONE`) on scheduled runs.

### P2 — AI Integration & CI/CD (Sprints 16–17)
- **AI Task Assistant (Sprint 16):** Summarize long issue descriptions and propose checklist subtasks via Gemini API.
- **CI/CD & Production Hardening (Sprint 17):** GitHub Actions lint/test checks, automated Vercel previews, and final production release.

---

## 4. Planned REST API Endpoints

| Endpoint | Method | Auth / Role | Description |
| :--- | :--- | :--- | :--- |
| `/api/auth/register` | `POST` | Public | Create user account (`ADMIN` or `MEMBER`) |
| `/api/auth/login` | `POST` | Public | Verify credentials and issue session cookie |
| `/api/projects` | `GET`, `POST` | Authenticated | List user's projects or create a new workspace |
| `/api/projects/[id]` | `GET`, `PATCH`, `DELETE` | `ADMIN` (write) | Fetch project details, manage members, or archive |
| `/api/tasks` | `GET`, `POST` | Member | Query tasks by `projectId` / filters or create task |
| `/api/tasks/[id]` | `GET`, `PATCH`, `DELETE` | Member / Admin | View, edit fields, or delete a task |
| `/api/tasks/[id]/move` | `PATCH` | Member | Update task `status` & `order` and log activity |
| `/api/activity` | `GET` | Member | Fetch recent `activity_logs` for a project |
| `/api/cron/deadlines` | `GET` | Cron Secret | Daily scan for tasks due within 24 hours |

---

## 5. UI/UX Wireframes (Desktop & Mobile)

> **Figma Public Link:** `[Add your public Figma link here before submitting]`  
> *(Wireframe exports generated for all 4 core viewports are embedded below.)*

### 5.1 Auth & Role Onboarding
![Auth Wireframe](docs/wireframes/01-auth.png)

### 5.2 Main Kanban Dashboard
![Kanban Dashboard Wireframe](docs/wireframes/02-kanban-dashboard.png)

### 5.3 Task Details & Assignment View
![Task Details Wireframe](docs/wireframes/03-task-details.png)

### 5.4 Mobile Responsive Viewports (`390px`)
![Mobile Responsive Wireframe](docs/wireframes/04-mobile-view.png)

---

## 6. Database Schema (ERD) & System Architecture

### 6.1 MongoDB Entity Relationship Diagram
![TaskMatrix MongoDB ERD](docs/erd-diagram.png)

#### Collections Summary
1. **`users`**: `_id`, `name`, `email` (unique), `passwordHash`, `role` (`ADMIN | MEMBER`), `avatarUrl`, `createdAt`
2. **`projects`**: `_id`, `key`, `name`, `description`, `ownerId` (`Ref: users`), `memberIds[]` (`Ref: users[]`), `createdAt`
3. **`tasks`**: `_id`, `projectId` (`Ref: projects`, indexed), `title`, `description`, `status` (`TODO | IN_PROGRESS | IN_REVIEW | DONE`), `priority` (`LOW | MEDIUM | HIGH`), `assigneeId` (`Ref: users`), `dueDate`, `order`, `createdAt`
4. **`activity_logs`**: `_id`, `projectId` (`Ref: projects`), `taskId` (`Ref: tasks`), `actorId` (`Ref: users`), `action`, `summary`, `createdAt`

### 6.2 System Architecture Diagram
![TaskMatrix System Architecture](docs/architecture-diagram.png)

---

## 7. 4-Week Execution Roadmap

- **Sprint 14 (MVP):** Auth/RBAC, Project workspace creation, and core Kanban Task CRUD connected to MongoDB Atlas.
- **Sprint 15 (Workflow):** Drag-and-drop persistence, search/priority filters, activity feed, and deadline cron handler.
- **Sprint 16 (AI & Polish):** Gemini API task summarization, optimistic UI updates, loading skeletons, and accessibility pass.
- **Sprint 17 (Go-Live):** GitHub Actions CI checks, ESLint/Jest test suite, environment hardening, and Vercel production launch.
