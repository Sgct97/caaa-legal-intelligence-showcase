# CAAA Legal Intelligence Platform

Full-stack legal research tool for California workers compensation attorneys. Searches CAAA listserv archives and uses AI to surface the messages that actually matter.

Includes a FastAPI backend and a Tailwind frontend.

## What it does

1. User enters a natural language query or structured search fields
2. AI converts the query into optimal search parameters
3. Playwright scrapes CAAA listserv archives with an authenticated session
4. Claude scores each result for relevance to the original question
5. Ranked results return to the user with context

## Tech stack

**Backend**
- Python, FastAPI, Playwright
- PostgreSQL for searches, messages, and analyses
- Claude for query enhancement and relevance scoring
- JWT auth, bcrypt passwords, Fernet cookie encryption
- Background worker pool for long-running searches

**Frontend**
- HTML, Tailwind CSS, vanilla JavaScript
- Password-protected access gate
- Responsive research workflow UI

## Architecture

```
Frontend (Tailwind UI)
        |
        v
FastAPI + Worker Pool
        |
        +-- Query enhancer (Claude)
        +-- Playwright scraper
        +-- Relevance analyzer (Claude)
        |
        v
PostgreSQL
```

## Security highlights

- JWT token generation and validation
- bcrypt password hashing
- Encrypted session cookies
- Audit logging for security events

## Note

This is a portfolio summary. Production code, credentials, and client data live in private repositories.
