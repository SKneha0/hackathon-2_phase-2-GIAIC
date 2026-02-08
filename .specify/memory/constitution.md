<!-- SYNC IMPACT REPORT
Version change: 1.0.0 → 1.1.0
Modified principles:
- Principle 1: Template → Spec-Driven Development
- Principle 2: Template → Zero Manual Coding
- Principle 3: Template → Modular Architecture
- Principle 4: Template → User Isolation
- Principle 5: Template → Technology Stack Compliance
- Principle 6: Template → Authentication Enforcement
Added sections: None
Removed sections: None
Templates requiring updates:
- .specify/templates/plan-template.md ✅ updated
- .specify/templates/spec-template.md ✅ updated
- .specify/templates/tasks-template.md ✅ updated
- .specify/templates/commands/*.md ✅ reviewed
Follow-up TODOs: None
-->

# Hackathon Phase 2 – Todo Full-Stack Web Application Constitution

## Core Principles

### I. Spec-Driven Development
All implementation must be driven by specifications in the /specs folder; All features and functionality must be defined in spec documents before implementation begins; Every code change must be traceable to a specific requirement in the specifications.

### II. Zero Manual Coding
All implementation must be generated via Claude Code using Spec-Kit references; No manual coding is allowed unless explicitly through automated generation tools; All changes must be reproducible through spec-driven processes.

### III. Modular Architecture
Modular architecture through agents and skills with clear separation of concerns; Defined roles for Main Agent, Task Agent, Auth Agent, and UI Agent; Clean interfaces between components with well-defined responsibilities.

### IV. Complete User Isolation and Data Ownership
Every API endpoint must filter data by authenticated user_id; Users can only access their own tasks and data; No data leakage between users under any circumstances; Strict enforcement of task ownership through user_id foreign keys.

### V. Technology Stack Compliance
Strict adherence to specified technology stack: Next.js 16+, FastAPI, SQLModel, Neon Serverless PostgreSQL, Better Auth with JWT, Tailwind CSS; No external libraries beyond the specified stack; Monorepo structure must follow documented layout exactly.

### VI. Stateless Authentication Enforcement
Better Auth configured with JWT plugin and shared BETTER_AUTH_SECRET between frontend and backend; No session storage on backend - authentication must be stateless (JWT only); All CRUD operations must enforce task ownership through verified authentication.

## Security and Access Control Standards

All API endpoints must require valid JWT token for access; Database schema must match specifications exactly with users table managed by Better Auth and tasks table with user_id foreign key; All database queries filtered by authenticated user_id; No direct database access from frontend - all operations via protected FastAPI endpoints.

## Development Workflow

All references in prompts must use @specs/path/to/file.md format; Code structure must follow guidelines in root CLAUDE.md, frontend/CLAUDE.md, and backend/CLAUDE.md; Responsive, clean UI using Tailwind CSS and Next.js App Router (server components by default); Every change must be specifiable and traceable.

## Governance

Constitution supersedes all other development practices and must be strictly followed; All amendments to this constitution require formal documentation and approval; All pull requests and reviews must verify compliance with these principles; Code changes must be accompanied by corresponding spec updates; All implementations must be fully testable and verifiable against acceptance criteria.

**Version**: 1.1.0 | **Ratified**: 2026-02-05 | **Last Amended**: 2026-02-05