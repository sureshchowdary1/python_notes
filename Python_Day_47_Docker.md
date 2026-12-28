# Python Day 47 Notes: Docker

## 1. Ideas
An **image** is a packaged app. A **container** is a running image.
## 2. Dockerfile
```dockerfile
FROM python:3.13-slim
WORKDIR /code
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app app
RUN useradd -m appuser
USER appuser
CMD ["fastapi", "run", "app/main.py", "--port", "8000"]
```
## 3. compose.yaml
```yaml
services:
  api:
    build: .
    ports: ["8000:8000"]
    env_file: .env
    depends_on: [db]
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes: ["pgdata:/var/lib/postgresql/data"]
volumes:
  pgdata:
```
```bash
docker compose up --build
```
Inside Compose the database host is `db`, not `localhost`. Add `.env` to `.dockerignore`.
## 4. Practice
- [ ] Run your expense API in a container
