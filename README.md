# AI Task Manager — CI/CD starter

This is the **finished application** from the Spring AI week (Spring Boot + Spring AI API, React + TypeScript front end),
with **nothing** for Docker, CI/CD or AWS yet. You add every one of those files yourself, step by step, with
**`CICD_GUIDE.md`** (in `Day3_AWS_Deployment/CICD_End_to_End/`, next to this project).

| Already here (don't change it) | You create, following the guide |
|---|---|
| `api/`: the Spring Boot app and all its tests | the PostgreSQL driver + `application-prod.properties` |
| `web/`: the React app, `package-lock.json` | `api/Dockerfile`, `api/.dockerignore` |
| `.gitignore` (already ignores `.env` and `*.pem`) | `web/Dockerfile`, `web/.dockerignore`, `web/nginx.conf` |
| | `compose.yaml`, `.env.example` |
| | `.github/workflows/pipeline.yml` |
| | `deploy/server-setup.sh`, `deploy/compose.prod.yaml`, `deploy/Caddyfile`, `deploy/deploy.sh`, `deploy/env.production.example` |

## Check that it runs before you start

```bash
# terminal 1: the API (Java 17)          → http://localhost:8080/api/tasks
cd api
export ANTHROPIC_API_KEY=sk-ant-...      # Windows PowerShell: $env:ANTHROPIC_API_KEY="sk-ant-..."
mvn spring-boot:run

# terminal 2: the React app (Node 24)    → http://localhost:5173
cd web
npm install
npm run dev
```

`mvn test` (in `api/`) needs no key and no database: the tests use fake AI models and H2.

The finished version of everything you will build is in the `solution` folder.
