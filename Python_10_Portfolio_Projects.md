# 10 Python Portfolio Projects

Build them in order. Each one adds a new skill.

## Setup for every project
- Separate GitHub repository and virtual environment
- Layout: `app/` (routers, services, models), `tests/`, `pyproject.toml`
- Settings from environment variables; commit `.env.example`, never `.env`
- `ruff` for style, `pytest` for tests, GitHub Actions to run both
- README with purpose, screenshots, setup steps and design decisions

## Security for every project
- Validate all input with Pydantic
- Use parameterized queries or an ORM
- Hash passwords; give tokens a short expiry
- Check on the server that the user owns each record
- Allow only your own frontend in CORS
- Never log passwords, tokens or personal data
- Run `pip-audit` for vulnerable libraries

## The projects

### 1. Expense manager (FastAPI, Angular, PostgreSQL)
- **Features:** login, categories, monthly reports, CSV export
- **Setup:** SQLAlchemy, Alembic migrations
- **Security:** per-user data checks; neutralize CSV cells starting with `= + - @`
- **Shows:** full stack basics

### 2. Team task board with roles
- **Features:** projects, members, admin and member roles, comments, live updates with WebSockets
- **Setup:** PostgreSQL, service layer
- **Security:** role checks on every endpoint and WebSocket connection
- **Shows:** authorization and real-time work

### 3. Secure file sharing service
- **Features:** upload, expiring share links, download history
- **Setup:** local storage first, then cloud object storage
- **Security:** size and type limits, random stored names, no path traversal, expiring random links
- **Shows:** safe file handling

### 4. URL shortener with analytics
- **Features:** short links, click statistics, caching
- **Setup:** PostgreSQL, Redis
- **Security:** rate limiting, allow only `http` and `https` links
- **Shows:** performance and caching

### 5. Price and website monitor
- **Features:** scheduled checks, price history, email alerts
- **Setup:** httpx, a scheduler, a background worker
- **Security:** follow each site's terms and `robots.txt`; block requests to private network addresses (SSRF)
- **Shows:** async and automation

### 6. Data import and report pipeline
- **Features:** upload large CSV or Excel files, clean, validate, chart
- **Setup:** pandas, background jobs, job status endpoint
- **Security:** file limits; no real personal data in the repository
- **Shows:** data processing

### 7. Authentication service
- **Features:** register, email verification, password reset, refresh tokens, logout
- **Setup:** PostgreSQL, Redis, Docker Compose
- **Security:** rotate refresh tokens, single-use reset links, limit login attempts
- **Note:** for learning; real products often use an established identity provider
- **Shows:** security depth

### 8. AI document assistant (RAG)
- **Features:** upload documents, ask questions, answers with sources
- **Setup:** an LLM API, embeddings, a vector store such as pgvector
- **Security:** each user searches only their own documents; treat document text as untrusted (prompt injection); keep API keys on the server; set spending limits
- **Shows:** practical AI skills

### 9. AI agent for support tickets
- **Features:** classify tickets, draft replies, call tools
- **Setup:** an LLM API with tool calling, an evaluation test set
- **Security:** human approval before sending or changing anything; limit what tools can do; log actions
- **Shows:** agent design

### 10. Capstone: deployed SaaS app
- **Features:** combine your best project with AI features, user plans and an admin page
- **Setup:** Docker, CI/CD, cloud hosting, monitoring, database backups
- **Security:** HTTPS, secrets manager, rate limits, dependency scanning
- **Shows:** you can ship and run software

## For your portfolio
Projects 1, 3, 8 and 10 finished well are worth more than ten half-done ones. For each, add a live demo or short video.
