# URL Shortener API

A backend URL shortening service built using **Python, FastAPI, PostgreSQL, and Redis**.

The application converts long URLs into short, shareable links while providing authenticated URL management, redirection, click tracking, caching, and rate limiting.

## Live Demo

- **API Documentation:** https://url-shortener-api-nute.onrender.com/docs
- **Source Code:** https://github.com/mahesh-bagali/url-shortener-api

## Features

### URL Management
- Generate unique short URLs.
- Store original and shortened URLs.
- Manage URLs associated with authenticated users.
- Retrieve and manage user-owned URLs.
- Redirect short URLs to their original destinations.

### Authentication and Security
- JWT-based authentication.
- Argon2 password hashing.
- User-specific URL ownership.
- Protected API endpoints.
- Rate limiting using SlowAPI.

### Performance and Tracking
- Redis caching for shortened URL lookups.
- Cache expiration using TTL.
- Automatic cache expiration after 3600 seconds.
- Click count tracking.
- PostgreSQL persistence.

### Development and Deployment
- FastAPI REST API.
- SQLAlchemy ORM.
- Docker containerization.
- Pytest automated testing.
- OpenAPI documentation.

## Tech Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Framework | FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Caching | Redis |
| Authentication | JWT |
| Password Hashing | Argon2 |
| Rate Limiting | SlowAPI |
| Testing | Pytest |
| Containerization | Docker |
| Deployment | Render, Neon, Upstash Redis |

## How It Works

```text
        User
          |
          v
     FastAPI API
          |
          v
    Authentication
          |
          v
     URL Creation
          |
          v
      PostgreSQL
          |
          v
     Short Code
          |
          v
    Redis Cache
          |
          v
   Shortened URL
          |
          v
    User Redirect
          |
          v
   Original Website
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/mahesh-bagali/url-shortener-api.git
cd url-shortener-api
```

### 2. Create a virtual environment

Windows:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file and configure the PostgreSQL connection, Redis connection, JWT settings, and other required values using the variable names expected by the application.

### 5. Start the application

```bash
uvicorn app.main:app --reload
```

The application will run at:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

## Testing

Run the automated test suite:

```bash
pytest
```

Latest documented test results:

- 48 tests passed.
- 3 warnings.
- 2 subtests.

## What I Learned

- Designing URL shortening services.
- Generating unique short codes.
- Implementing authentication and user ownership.
- Using Redis for caching and TTL management.
- Implementing HTTP redirects.
- Tracking URL click activity.
- Applying API rate limiting.
- Containerizing and testing backend applications.

## Author

**Mahesh Bagali**

- Portfolio: https://mahesh-bagali.github.io/
- GitHub: https://github.com/mahesh-bagali
- LinkedIn: https://www.linkedin.com/in/mahesh-bagali/
- Email: mahesh.bagali.dev@gmail.com

---

*Built with Python and FastAPI.*
