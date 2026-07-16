# OmniFlow PM — Internal MVP Starter

A premium, SaaS-ready project management frontend built with Next.js App Router and TypeScript.

## Included screens

- Login
- Owner dashboard
- Projects
- My Tasks
- Calendar
- Team Members
- Reports & Insights
- Workspace Settings

## Current state

This first milestone is a frontend scaffold with typed mock data. Buttons and forms are intentionally ready for the next phase: PostgreSQL/Prisma, authentication, server actions, role permissions and real task CRUD.

## Run locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Recommended next sprint

1. Add PostgreSQL + Prisma schema
2. Add Better Auth/Auth.js authentication
3. Add Workspace, User, Membership and Role models
4. Implement Project and Task CRUD
5. Add Kanban drag-and-drop
6. Add timer sessions and daily work logs
7. Add manager-only private reports

## Suggested environment variables for next phase

```env
DATABASE_URL="postgresql://..."
AUTH_SECRET="..."
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```
