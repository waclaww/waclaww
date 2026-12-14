# Trainee Backend Developer (Go / Python)

I build backends in Go and Python and I'm looking for a trainee internship. I run **ScheduleVSTC**, a timetable service with a PWA, a Telegram bot and push notifications, used by **1,500+ people every month**.

Recently I rewrote the project's backend from FastAPI to Go using Clean Architecture and migrated all clients to the new API with zero downtime.

---

## 🛠 Tech Stack

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

| Area | Technologies |
|---|---|
| **Go** | Go 1.26, Fiber, GORM, pgx, database/sql, context |
| **Python** | FastAPI, Django, SQLAlchemy, Alembic, pydantic, requests, BeautifulSoup4, pyTelegramBotAPI |
| **APIs** | REST, HTTP, Telegram Bot API, Firebase Cloud Messaging |
| **Databases** | PostgreSQL (transactions, `SELECT FOR UPDATE`, upsert), SQL, MySQL, SQLite |
| **Infrastructure** | Docker, docker-compose, healthchecks, Linux VPS, Vercel |
| **Architecture** | Clean Architecture, ports & adapters, constructor-based DI |
| **Frontend** | React 19, Vite, PWA (Workbox), React Native, TypeScript |

---

## 🚀 Projects

### ScheduleVSTC — Go API
`Go` `Fiber` `GORM` `PostgreSQL 18` `Docker Compose`

- Rewrote the backend from FastAPI to Go as a drop-in replacement: legacy endpoints and response formats preserved
- Split the service into `domain` / `usecase` / `adapter` layers, with repositories hidden behind interfaces
- Designed a normalized PostgreSQL schema (`groups`, `days`, `bell_slots`, `lessons`, `pages`)
- Built an idempotent timetable-day upsert: SHA-256 comparison and a transaction with `SELECT FOR UPDATE`
- Added a versioned `/api/v1` API with write access protected by a Bearer token
- Multi-stage Docker image, migrations shipped as a separate binary, healthcheck in docker-compose

### Schedule-VSTC — Python REST API
`FastAPI` `SQLAlchemy` `Alembic` `PostgreSQL`

- Timetable API with CRUD and migrations
- Sync script for the vgtk.by website

### Parser & Telegram Bot
`Python` `requests` `BeautifulSoup4` `pydantic` `pyTelegramBotAPI`

- The parser fetches the timetable from vgtk.by every 30 minutes and writes it to the API
- If the server IP gets blocked, the parser reports it to a Telegram log bot
- Migrated the bot to the new API; metrics are stored in SQLite

### ScheduleVSTC-PWA-open
`React 19` `Vite` `Workbox` `Firebase Cloud Messaging`

- Timetable PWA client with offline cache, also works as a Telegram Mini App
- Push notifications are sent only when the published date changes

---

## 🎓 Education

**VSTC (УО «ВГТК»)** — Web Resource Development and Maintenance (graduating 02.07.2028)

---

## 📫 Get in touch

[![Telegram](https://img.shields.io/badge/Telegram-@studx__support-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/studx_support)
[![Email](https://img.shields.io/badge/Email-waclawbolshakov@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:waclawbolshakov@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-waclaww-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/waclaww)
