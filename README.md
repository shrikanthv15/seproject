# seproject
*Modular Flask backend for a software engineering course project with auth, admin workflows, content management, and support features on SQLite.*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## Overview
`seproject` is a Python backend organized as a feature-modular monolith, with modules for authentication, users, admin, announcements, lectures, documents, reports, and support/helpdesk flows. The application entry point is `backend/app.py`, with business logic grouped under `backend/func/` (e.g., `auth.py`, `admin.py`, `documents.py`). It persists data to a local SQLite database (`backend/instance/seproject.db`) and includes an email configuration module (`backend/func/configmail.py`) for notifications.

## System Architecture
```mermaid
graph TD
Client[Client]
FlaskApp[Flask App]
Auth[Auth Module]
Admin[Admin Module]
Content[Content Modules]
Support[Support Module]
Reports[Reports Module]
Email[Email Service]
SQLiteDB[SQLite Database]

Client -->|REST| FlaskApp
FlaskApp -->|call| Auth
FlaskApp -->|call| Admin
FlaskApp -->|call| Content
FlaskApp -->|call| Support
FlaskApp -->|call| Reports
Auth -->|SQL| SQLiteDB
Admin -->|SQL| SQLiteDB
Content -->|SQL| SQLiteDB
Support -->|SQL| SQLiteDB
Reports -->|SQL| SQLiteDB
FlaskApp -->|send| Email
```

## Tech Stack
| Category | Technologies |
|----------|-------------|
| Backend  | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) |
| Database | ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |

## Quick Start
Prerequisites: Python 3.9+.

```bash
git clone https://github.com/shrikanthv15/seproject.git
cd seproject

python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

pip install -r backend/r.txt
python backend/app.py
```

## Key Features
- Feature-based modular monolith: clear separation of concerns via `backend/func/` modules like `auth.py`, `admin.py`, `announcements.py`, `lectures.py`, and `documents.py`.
- SQLite-backed persistence out of the box using the checked-in database at `backend/instance/seproject.db` for quick local development.
- Built-in support/helpdesk and reporting modules (`support.py`, `reports.py`) to cover operational workflows beyond core CRUD.
- Email/notification plumbing via `configmail.py`, enabling outbound messaging for account and system events.