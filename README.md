# Personal Financial Planner

A personal finance backend with a FastAPI API, PostgreSQL storage, and Alembic migrations. Analytics are visualized in a Power BI dashboard.

## Features

- REST API built with FastAPI and documented via Swagger UI
- PostgreSQL database (SQLite supported for quick local testing)
- Schema versioning with Alembic
- Configuration through environment variables
- Dockerized database for consistent local setup

## Tech Stack

- Python, FastAPI, Pydantic
- SQLAlchemy, Alembic
- PostgreSQL (Docker)
- Power BI

## Project Structure

```
financial-planner/
├── app/
│   ├── main.py        # FastAPI entry point
│   ├── config.py      # Settings loaded from .env
│   ├── database.py    # Engine, session, and Base
│   └── models.py      # SQLAlchemy models
├── alembic/           # Migration scripts
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

## Getting Started

### Prerequisites

- Python 3.11+
- Docker Desktop

### 1. Clone the repository

```bash
git clone https://github.com/tayo-ak/financial-planner.git
cd financial-planner
```

### 2. Create a virtual environment and install dependencies

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure environment variables

Copy the example file and adjust the values if needed:

```bash
cp .env.example .env             # Windows: copy .env.example .env
```

### 4. Start the database

```bash
docker compose up -d db
```

### 5. Apply migrations

```bash
alembic upgrade head
```

### 6. Run the API

```bash
uvicorn app.main:app --reload
```

Then open:

- API docs: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

## Environment Variables

| Variable       | Description                          | Example                                                                 |
|----------------|--------------------------------------|-------------------------------------------------------------------------|
| `DATABASE_URL` | SQLAlchemy connection string         | `postgresql+psycopg://finance:finance_dev_pw@localhost:5432/financial_planner` |

## Development

Create a new migration after changing models:

```bash
alembic revision --autogenerate -m "describe the change"
alembic upgrade head
```

## Roadmap

- [ ] Accounts and transactions endpoints
- [ ] Budget categories and spending limits
- [ ] AI budget coach (Claude API)
- [ ] Authentication with JWT
- [ ] Rate limiting and audit logging
- [ ] Power BI dashboard

## License

MIT
