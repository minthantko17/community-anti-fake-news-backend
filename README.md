# Red Hair - Anti Fake News System

Red Hair is a community platform for spotting fake news. Members share news stories, and other users weigh in with comments, supporting evidence such as images, and a vote of **fake** or **not fake**. The votes add up to a verdict on each story, while admins moderate content and manage user roles.

This repository holds the backend: a Spring Boot REST API that handles authentication, news, comments, voting and image uploads. It was built as a team project for SE331 Component-Based Software Development (course code 953331, semester 1/2025).

## Team members

- 652115050 - Siraphop Guntiya (Sec - 701)
- 662115510 - Min Thant Ko (Sec - 701)
- 662115515 - Saw Rory Yin (Sec - 701)

## Individual contributions: Min Thant Ko

- **Security:** integrated and adapted JWT authentication and role-based access control with Spring Security.
- **User management:** developed profile endpoints for self-service editing and administrative role management.
- **File storage:** implemented image uploads using Supabase Storage through its S3-compatible API.
- **Content moderation:** introduced soft deletion for news and comments, with separate public and administrator views.
- **DevOps:** containerized the application with Docker and automated deployment with GitHub Actions.

## Repository links

- Frontend: https://github.com/minthantko17/community-anti-fake-news-frontend.git
- Backend: https://github.com/minthantko17/community-anti-fake-news-backend.git

---

## Features

- Registration and login with JWT access and refresh tokens
- Three roles: reader, member and admin
- News posting, search and filtering, with pagination
- Comments that carry a `fake` or `not-fake` vote, which updates the news verdict
- Soft delete and restore for news and comments (admin)
- Image upload to Supabase Storage

## Tech stack

| Area | Technology |
| :--- | :--- |
| Language | Java 17 |
| Framework | Spring Boot 3.5.6 (Web, Data JPA, Security) |
| Database | MySQL |
| File storage | Supabase Storage (S3-compatible API, AWS SDK) |
| Authentication | JWT (jjwt) |
| Build | Maven, Lombok, MapStruct |
| Deployment | Docker, Docker Compose, GitHub Actions, AWS EC2 |

---

## System architecture

```mermaid
flowchart LR
    user([User's browser])
    frontend[Frontend web app]
    subgraph vm[Backend VM - Docker Compose]
        backend[Spring Boot API<br/>port 8999]
        db[(MySQL<br/>port 3306)]
        pma[phpMyAdmin<br/>port 9000]
    end
    storage[(Supabase Storage)]

    user -->|loads pages| frontend
    user -->|REST + JWT| backend
    backend -->|JPA| db
    backend -->|upload images| storage
    user -->|view images| storage
    pma --> db
```

### Project structure

```
src/main/java/se331/project
├── config/       sample data loaded at startup
├── controller/   REST endpoints
├── service/      business logic
├── dao/          data access
├── repository/   Spring Data JPA interfaces
├── entity/       News, Comment, UserProfile
├── dto/          response objects
├── security/     authentication, JWT, users and tokens
└── util/         mapper and Supabase storage
```

### Data model

```mermaid
erDiagram
    USER ||--o| USER_PROFILE : has
    USER ||--o{ TOKEN : owns
    USER_PROFILE ||--o{ NEWS : reports
    USER_PROFILE ||--o{ COMMENT : writes
    NEWS ||--o{ COMMENT : receives
```

---

## Running locally

### Prerequisites

- JDK 17 (newer versions such as 24 fail to compile this project)
- Docker with Docker Compose
- A Supabase project with a storage bucket and S3 access keys

### Steps

1. Create your environment file and fill it in:
   ```bash
   cp .env.example .env
   ```
2. Set your Supabase `endpoint`, `endpoint_output`, `bucket` and `region` in `src/main/resources/application.yml`.
3. Start MySQL and phpMyAdmin:
   ```bash
   docker compose up -d
   ```
4. Start the application from the project root:
   ```bash
   ./mvnw spring-boot:run      # Windows PowerShell: .\mvnw.cmd spring-boot:run
   ```

The API runs at `http://localhost:8080` and phpMyAdmin at `http://localhost:9000`.

### Environment variables

| Name | Description |
| :--- | :--- |
| `SUPABASE_ACCESS_KEY` | Supabase S3 access key |
| `SUPABASE_SECRET_KEY` | Supabase S3 secret key |
| `JWT_SECRET` | Base64 signing key, at least 32 bytes |
| `CORS_ALLOWED_ORIGINS` | Comma-separated frontend URLs. Defaults to `http://localhost:5173` |
| `DB_HOST` | Database host. Defaults to `localhost`; compose sets `db` in production |

### Sample accounts

These are created at startup for development. All use the password `password`.

| Username | Role |
| :--- | :--- |
| `admin` | Admin |
| `member`, `member2`, `member3` | Member |
| `reader`, `reader2` | Reader |

> **Data is not persistent.** `ddl-auto` is `create-drop`, so tables are recreated on each start and sample data is reloaded.

---

## Deployment

A push to the `prod` branch runs `.github/workflows/vm-deployment.yml`.

```mermaid
flowchart LR
    push([Push to prod]) --> build[GitHub Actions<br/>Maven build]
    build --> image[Build Docker image]
    image --> hub[(Docker Hub)]
    hub --> vm[VM pulls the image and<br/>restarts Docker Compose]
```

The VM needs Docker with Docker Compose. Add these under **Settings → Secrets and variables → Actions**:

| Type | Name |
| :--- | :--- |
| Secret | `DOCKER_HUB_USERNAME`, `DOCKER_HUB_TOKEN` |
| Secret | `HOST_SERVER`, `HOST_USER_NAME`, `HOST_SSH_PRIVATE_KEY` |
| Secret | `SUPABASE_ACCESS_KEY`, `SUPABASE_SECRET_KEY`, `JWT_SECRET` |
| Variable | `CORS_ALLOWED_ORIGINS` |

To publish under a different Docker Hub account, change the image name in both the workflow and `docker-compose-prod.yml`.

Before using this for real data, change the default database password, restrict ports 3306 and 9000, remove the sample accounts, set `ddl-auto` to `update` and add a named volume for MySQL.

---

## API endpoints

Protected endpoints expect the header `Authorization: Bearer <access_token>`.

### Authentication

| Method | Endpoint | Access | Description | Parameters |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/api/v1/auth/register` | Public | Register as a reader and log in | Body: `RegisterRequest` |
| POST | `/api/v1/auth/authenticate` | Public | Log in | Body: `username`, `password` |
| POST | `/api/v1/auth/refresh-token` | Refresh token | Get a new access token | Header: `Bearer <refresh_token>` |
| POST | `/api/v1/auth/logout` | Access token | Log out | - |

### News

| Method | Endpoint | Access | Description | Parameters |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/news` | Public | List visible news | Query: `status`, `searchBy`, `search`, `page`, `size` |
| GET | `/admin/news` | Admin | List all news, including deleted | Query: same as above |
| GET | `/news/{id}` | Public | Get one news item | Path: `id` |
| POST | `/news` | Member, Admin | Post news | Body: `News` |
| DELETE | `/news/{id}` | Logged in | Delete permanently | Path: `id` |
| POST | `/news/{id}/toggle-delete` | Admin | Soft delete or restore | Path: `id`, Body: `isDeleted` |

`status` is `all`, `fake` or `not-fake`. `searchBy` is `title`, `content` or `reporter`. `page` starts at 0. The total count is returned in the `x-total-count` header.

### Comments

| Method | Endpoint | Access | Description | Parameters |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/news/{id}/comments` | Public | List visible comments | Path: `id`, Query: `page`, `size` |
| GET | `/admin/news/{id}/comments` | Admin | List all comments, including deleted | Path: `id`, Query: `page`, `size` |
| POST | `/news/{newsId}/comments` | Logged in | Comment and vote | Path: `newsId`, Query: `authorId`, Body: `Comment` |
| DELETE | `/comments/{id}` | Logged in | Delete permanently | Path: `id` |
| POST | `/comments/{id}/toggle-delete` | Admin | Soft delete or restore | Path: `id`, Body: `isDeleted` |

### User profiles

| Method | Endpoint | Access | Description | Parameters |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/users/profiles` | Admin | List profiles | Query: `_limit`, `_page` (starts at 1) |
| GET | `/users/profiles/{id}` | Admin | Get one profile | Path: `id` |
| PUT | `/users/profiles/{id}` | Admin | Update roles | Path: `id`, Body: list of roles |
| GET | `/profiles/me` | Logged in | Get your own profile | - |
| PUT | `/profiles/me` | Logged in | Edit your own profile | Body: `UserProfile` |

### File upload

| Method | Endpoint | Access | Description | Parameters |
| :--- | :--- | :--- | :--- | :--- |
| POST | `/uploadImage` | Public | Upload a jpg, jpeg, png or gif (max 10 MB) | Form: `image` |
| POST | `/uploadFile` | Logged in | Upload any file (max 10 MB) | Form: `file` |
