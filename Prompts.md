# Prompts Log

This file documents the prompts used during Sprint 13 to define the TaskMatrix Capstone PRD, normalize the MongoDB schema, map API routes, and plan the UI wireframes.

## 1. Project Selection & Scope Definition
> "Compare the three Capstone options (EduCore, VitalSync, TaskMatrix) for a single-developer 4-week build on Next.js, Tailwind CSS, Shadcn UI, and MongoDB. Recommend the cleanest scope that avoids scope creep while covering RBAC, CRUD pipelines, scheduled deadline checks, and AI summarization in later sprints."

## 2. PRD & Prioritized Feature Roadmap
> "Draft a structured PRD inside README.md for TaskMatrix (Fullstack track). Break down P0 (Auth, RBAC, Project & Kanban Board CRUD), P1 (Drag-and-drop ordering, priority tags, deadline cron job, activity feed), and P2 (Sprint 16 Gemini AI task summary + Sprint 17 CI/CD). Keep a clear 4-week sprint breakdown for Sprints 14 through 17."

## 3. MongoDB Schema Normalization (ERD)
> "Design a normalized 4-collection MongoDB schema for TaskMatrix: `users`, `projects`, `tasks`, and `activity_logs`. Include ObjectId references, status/priority enums, composite indexes for board queries (`projectId` + `status`), and clear 1:N relationships."

## 4. API Contracts & Route Planning
> "Define REST endpoints under Next.js App Router for authentication (`/api/auth/register`, `/api/auth/login`), projects (`/api/projects`), Kanban tasks (`/api/tasks`, `/api/tasks/[id]`, `/api/tasks/[id]/move`), activity logs (`/api/activity`), and a deadline check endpoint (`/api/cron/deadlines`)."

## 5. UI/UX Wireframing (Desktop & Mobile)
> "Design clean low-to-mid-fidelity wireframes covering four key viewports: Auth & Role Onboarding, Main Kanban Dashboard with live activity feed, Task Details & Assignment modal, and a 390px mobile responsive layout."
