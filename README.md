# Text Analyzer API

A backend REST API for paragraph text analysis with user authentication, built using FastAPI, PostgreSQL, Redis, Celery, and Docker Compose.

## Features
- JWT authentication (register/login)
- Submit paragraphs for word frequency analysis
- Search top 10 paragraphs by word occurrence
- Background processing with Celery
- Dockerized setup

## Quick Start

```sh
git clone <your-repo-url>
cd text-analyzer-api
cp .env.example .env
```

Update `.env` with your secrets and database info.

```sh
docker-compose up --build
```

Access API at [http://localhost:8000](http://localhost:8000)
Docs at [http://localhost:8000/docs](http://localhost:8000/docs)

## Project Structure

See the assignment instructions for a full breakdown.
