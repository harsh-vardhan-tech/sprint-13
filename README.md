# TaskMatrix

TaskMatrix is an agile project management and Kanban workspace for software teams. It helps teams manage projects, assign tasks across board columns, track priorities and deadlines, and follow recent changes in an activity feed.

- **Track:** Fullstack Developer
- **Author:** Harsh Vardhan

## Tech Stack

| Area | Choice |
| :--- | :--- |
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS, Shadcn UI |
| Backend | Next.js Route Handlers, Zod validation |
| Database | MongoDB Atlas, Mongoose |
| Auth | Session cookies (JWT), bcrypt password hashing |
| Scheduled Jobs | Vercel Cron (`/api/cron/deadlines`) |
| AI (Phase 3) | Google Gemini API for task summaries |
| Hosting | Vercel |

## Core Features (Prioritized)

### P0: MVP (Week 1 / Sprint 14)
1. User registration and login with role support (`ADMIN` and `MEMBER`).
2. Project creation with a short key (such as `TM`) and member assignment.
3. Kanban task CRUD across four columns: `TODO`, `IN_PROGRESS`, `IN_REVIEW`, and `DONE`.

### P1: Workflow & CRUD Completion (Week 2 / Sprint 15)
1. Drag-and-drop card movement with saved column `order` via `PATCH /api/tasks/[id]/move`.
2. Search and filter controls by priority (`LOW`, `MEDIUM`, `HIGH`) and assignee.
3. Automatic project activity feed stored in `activity_logs`.
4. Daily cron job checking upcoming and overdue task deadlines.

### P2: AI & Deployment Polish (Weeks 3-4 / Sprints 16-17)
1. Optional Gemini API summary and subtask suggestions on the task details screen.
2. GitHub Actions lint/test checks and final production release on Vercel.

## Planned API Endpoints

| Endpoint | Method | Access | Purpose |
| :--- | :--- | :--- | :--- |
| `/api/auth/register` | `POST` | Public | Register a new user account |
| `/api/auth/login` | `POST` | Public | Sign in and set session cookie |
| `/api/projects` | `GET`, `POST` | Signed in | List user projects or create one |
| `/api/projects/[id]` | `GET`, `PATCH`, `DELETE` | Project Admin | View, update, or archive a project |
| `/api/tasks` | `GET`, `POST` | Member | Fetch filtered tasks or add a task |
| `/api/tasks/[id]` | `GET`, `PATCH`, `DELETE` | Member / Admin | Read, update, or remove a task |
| `/api/tasks/[id]/move` | `PATCH` | Member | Move task column/order and log event |
| `/api/activity` | `GET` | Member | Load recent activity for a project |
| `/api/cron/deadlines` | `GET` | Cron secret | Flag tasks nearing or past due date |

## UI/UX Wireframes

Wireframes cover four viewports across desktop and mobile (`390px`).  
Figma File: `Add public Figma share link here`

### Auth & Role Onboarding
![Auth Wireframe](docs/wireframes/01-auth.png)

### Main Kanban Dashboard
![Kanban Dashboard Wireframe](docs/wireframes/02-kanban-dashboard.png)

### Task Details & Assignment View
![Task Details Wireframe](docs/wireframes/03-task-details.png)

### Mobile Viewports
![Mobile Responsive Wireframe](docs/wireframes/04-mobile-view.png)

## Database Schema (ERD) & System Architecture

![TaskMatrix MongoDB ERD](docs/erd-diagram.png)

### Collections
- `users`: `_id`, `name`, `email` (unique), `passwordHash`, `role` (`ADMIN | MEMBER`), `avatarUrl`, `createdAt`
- `projects`: `_id`, `key`, `name`, `description`, `ownerId` (ref `users`), `memberIds` (ref `users[]`), `createdAt`
- `tasks`: `_id`, `projectId` (ref `projects`), `title`, `description`, `status` (`TODO | IN_PROGRESS | IN_REVIEW | DONE`), `priority` (`LOW | MEDIUM | HIGH`), `assigneeId` (ref `users`), `dueDate`, `order`, `createdAt`
- `activity_logs`: `_id`, `projectId` (ref `projects`), `taskId` (ref `tasks`), `actorId` (ref `users`), `action`, `summary`, `createdAt`

![TaskMatrix System Architecture](docs/architecture-diagram.png)
