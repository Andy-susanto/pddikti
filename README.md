# PDDikti API

Production API service for structured access to Indonesia's higher-education data from **Pangkalan Data Pendidikan Tinggi (PDDikti)**. Covers universities, study programs, lecturers, and students.

## Business Process

```
Client Request
     │
     ▼
┌─────────────────────────────────┐
│         FastAPI Gateway         │
│                                 │
│  ┌───────────────────────────┐  │
│  │   Middleware Pipeline     │  │
│  │  1. SEOHeadersMiddleware  │  │
│  │  2. APIStatusMiddleware   │  │
│  │  3. RequestIdentity       │  │
│  └───────────┬───────────────┘  │
│              │                  │
│  ┌───────────▼───────────────┐  │
│  │     Domain Routers        │  │
│  │  /api/search/*            │  │
│  │  /api/pt/*                │  │
│  │  /api/prodi/*             │  │
│  │  /api/dosen/*             │  │
│  │  /api/mhs/*               │  │
│  │  /api/stats/*             │  │
│  │  /api/prodi-bidang-ilmu/* │  │
│  └───────────┬───────────────┘  │
│              │                  │
│  ┌───────────▼───────────────┐  │
│  │       APIClient           │  │
│  │  Forward request to       │  │
│  │  upstream PDDikti API     │  │
│  └───────────┬───────────────┘  │
└──────────────┼──────────────────┘
               │
               ▼
     Upstream PDDikti API
               │
               ▼
     JSON / Image Response
               │
               ▼
     Client receives response
```

### Flow Description

1. **Client** sends an HTTP request to the API gateway.
2. **Middleware pipeline** processes the request sequentially:
   - **SEOHeadersMiddleware** — injects SEO and security headers (`X-Robots-Tag`, `X-Content-Type-Options`, `X-Frame-Options`, etc.).
   - **APIStatusMiddleware** — checks `API_AVAILABILITY` flag. When disabled, non-overview endpoints return `HTTP 503` with retry guidance and alternative endpoint info.
   - **RequestIdentityMiddleware** — extracts client IP and User-Agent from the incoming request and stores them in context variables for downstream use.
3. **Domain router** matches the path to the correct handler (`search`, `pt`, `prodi`, `dosen`, `mhs`, `stats`, or `prodi-bidang-ilmu`).
4. **APIClient** forwards the request to the upstream PDDikti API, attaching authentication headers, client IP forwarding (`X-Forwarded-For`, `X-Real-IP`), and a randomized User-Agent.
5. The upstream response (JSON or image) is parsed and returned to the client.

## API Modules

| Module                     | Prefix                    | Description                                                                                                           |
| -------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Overview**               | `/api/`                   | Service metadata, availability status, documentation links                                                            |
| **Search**                 | `/api/search/`            | Keyword search across PT, Prodi, Dosen, and Mahasiswa                                                                 |
| **Universities (PT)**      | `/api/pt/`                | Detail, study programs per semester, ratios, student metrics, study duration, name history, tuition, facilities, logo |
| **Study Programs (Prodi)** | `/api/prodi/`             | Detail, description, student/lecturer counts, name history, tuition, homebase lecturers, ratio lecturers              |
| **Lecturers (Dosen)**      | `/api/dosen/`             | Profile, education history, teaching history, research, community service, works, patents                             |
| **Students (Mahasiswa)**   | `/api/mhs/`               | Student profile and academic status                                                                                   |
| **Statistics**             | `/api/stats/`             | Aggregate counts and distributions for students, lecturers, universities, and study programs                          |
| **Prodi Bidang Ilmu**      | `/api/prodi-bidang-ilmu/` | Study programs filtered by field of science                                                                           |

## Production Endpoint

|                      | URL                                |
| -------------------- | ---------------------------------- |
| **Base URL**         | https://pddikti.rone.dev           |
| **API Root**         | https://pddikti.rone.dev/api/      |
| **Swagger UI**       | https://pddikti.rone.dev/api/docs  |
| **ReDoc**            | https://pddikti.rone.dev/api/redoc |
| **Web Explorer**     | https://pddikti.rone.dev/web       |
| **Alternative (HA)** | https://pddikti.fastapicloud.dev   |

## Quick Start

### Example Request

```bash
curl "https://pddikti.rone.dev/api/search/all/informatika/"
```

### Example Response

```json
{
  "code": 200,
  "message": "ok",
  "data": {
    "pt": [],
    "prodi": [],
    "dosen": [],
    "mahasiswa": []
  }
}
```

## Local Development

```bash
# Clone
git clone https://github.com/Andy-susanto/pddikti.git
cd pddikti

# Install dependencies (requires uv)
uv sync

# Copy and configure environment
cp .env.example .env
# Edit .env with required values

# Run dev server
uv run fastapi dev app/main.py
```

## Service Availability Behavior

When `API_AVAILABILITY` is set to `false`, the **APIStatusMiddleware** returns `HTTP 503` for all endpoints except:

- `/api/` (overview)
- `/api/docs`, `/api/redoc`, `/api/openapi.json` (documentation)

The response includes retry guidance, alternative endpoints, and support contacts.

## Tech Stack

- **FastAPI** — web framework
- **Starlette** — ASGI middleware
- **Requests** — upstream HTTP client
- **uv** — dependency and lock management
- **Vercel** — serverless deployment (Python 3.12)

## Project Structure

```
app/
├── main.py                 # FastAPI app entry point
├── api/
│   ├── router.py           # API router aggregation & endpoint catalog
│   ├── common.py           # Shared utilities (api_client, response helpers)
│   └── routes/
│       ├── overview.py     # Service metadata endpoint
│       ├── search.py       # Cross-entity keyword search
│       ├── pt.py           # University endpoints
│       ├── prodi.py        # Study program endpoints
│       ├── dosen.py        # Lecturer endpoints
│       ├── mahasiswa.py    # Student endpoints
│       ├── stats.py        # Aggregate statistics
│       └── prodi_bidang_ilmu.py  # Field-of-science endpoints
├── core/
│   ├── config.py           # Settings from environment variables
│   ├── middleware.py        # SEO, availability, and identity middleware
│   └── request_context.py  # Context vars for request identity
├── services/
│   └── api_client.py       # HTTP client for upstream PDDikti API
└── web/                    # Interactive web explorer UI
```

## License

- GNU Affero General Public License v3.0 — see `LICENSE`.
- Hosted API usage terms are documented separately in `HOSTED_API_TERMS.md`.
