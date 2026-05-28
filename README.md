# 🏢 Switchboard — Workspace Service

Organizational layer for the platform. Users get a default workspace on first login; they can create more and grant access to others. Tasks and assignments are scoped to a workspace — the Kanban board reads from here.

`Java 17` `Spring Boot 3.5.7` `PostgreSQL` `Prometheus`

## Architecture

```mermaid
graph LR
    GW["API Gateway"] --> WS["Workspace Service"]
    WS --> PG[("PostgreSQL\nworkspaces · tasks · assignments")]
    RS["Roadmap Service"] -->|Feign| WS
```

## Key Decisions
| Decision | Choice | Why |
|---|---|---|
| Activation endpoint | `POST /workspaces/activate` | Idempotent first-login workspace setup |
| Access control | `WorkspaceAccess` table | Role-based sharing without a separate auth service call |
| Health endpoint | `GET /health` | Simple liveness probe for orchestration |

## Endpoints
```
POST   /api/v1/workspaces/               create workspace
GET    /api/v1/workspaces/               list my workspaces
GET    /api/v1/workspaces/{id}           get workspace
PUT    /api/v1/workspaces/{id}           update
DELETE /api/v1/workspaces/{id}           delete
POST   /api/v1/workspaces/activate       first-login default workspace
POST   /api/v1/workspaces/{id}/access    grant access

POST   /api/v1/tasks/                    create task
GET    /api/v1/tasks/workspace/{id}      tasks for workspace
PUT    /api/v1/tasks/{id}                update
DELETE /api/v1/tasks/{id}                delete

POST   /api/v1/assignments/              create assignment
GET    /api/v1/assignments/workspace/{id} assignments for workspace
```

## Running
```bash
./mvnw spring-boot:run
# Needs: PostgreSQL
# Depends on: service-discovery :8761, config-server :8888
```
Swagger UI: `http://localhost:<port>/swagger-ui.html`
