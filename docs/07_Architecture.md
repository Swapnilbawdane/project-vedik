# API Specification

## Authentication
- POST /api/auth/register
- POST /api/auth/login (Returns JWT)

## Health Records
- GET /api/records/ (List locker)
- POST /api/records/upload (Upload report)
- GET /api/records/{id}/explain (AI summary)

## Medicine Reminders
- CRUD /api/medicines/
"@ | Out-File -FilePath "docs\06_API.md" -Encoding utf8

# Architecture Template
@"
# System Architecture

## High-Level Diagram

## Tech Stack Decisions
- **Backend:** Django (Batteries-included admin, ORM, security).
- **Frontend:** Next.js (SEO, SSR capabilities).
- **AI:** OpenAI (Fastest path to MVP).
