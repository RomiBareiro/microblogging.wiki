# High-Level Architecture Documentation

## Overview

This microblogging service, built with Go, allows users to register, create, edit, and delete posts. It follows best practices in backend development, focusing on simplicity and scalability. 

### Key Components:

1. **Backend Language**: Go (Golang)
2. **Database**: PostgreSQL
3. **Infrastructure**: Docker (containerized environment)
4. **API**: RESTful API exposed via HTTP
5. **Testing**: Unit tests for ensuring expected system behavior

## Architecture Design

The system follows a **Layered Architecture** with a **Ports & Adapters (Hexagonal)** flavor, clearly separating core logic from external concerns:

- **Domain Layer (`model`):**  
  - Defines domain entities (`User`, `Post`, `TimelineRequest`, etc.) and shared error types.
  - No dependencies on other packages.

- **Application Layer (`service`):**  
  - Exposes the `BlogService` interface and its implementation (`blogService`), orchestrating use cases (create/delete user, create/update posts, follow/unfollow, fetch timeline).  
  - Depends only on abstractions (`PostRepository`).

- **Infrastructure Adapters:**  
  - **Persistence Adapter (`repository`):**  
    - Defines the `PostRepository` interface and the PostgreSQL implementation (`DBConnector`) using **sqlx** and **zap** for logging.  
    - Implements all data‑access methods (Save, GetTimeline, FollowUser, etc.).  
  - **Transport Adapter (`server`):**  
    - HTTP handlers map incoming REST calls (JSON + validation via **go-playground/validator**) to `BlogService` methods.  
    - Encodes responses in a uniform success/error format.

- **Configuration & Wiring (`config`):**  
  - Bootstraps the database connection, logger, and wires adapters to the service.  
  - Starts the HTTP server at `/V1/...` routes.

This structure isolates your core business rules in `service` and `model`, while `server` and `repository` act as interchangeable adapters—making the system easy to test, extend or replace persistence and transport layers without touching the core logic.

## Technology Stack

- **Go**: Chosen for its simplicity, concurrency, and performance in handling HTTP requests and background tasks.
- **PostgreSQL**: A robust relational database used for storing user data and posts. The choice was made due to its reliability and rich feature set.
- **Docker**: Utilized for containerizing both the Go application and PostgreSQL database, ensuring consistent development, testing, and deployment environments.
- **Swagger**: API documentation is maintained with Swagger for easy interaction and understanding of the service endpoints.
- **GitHub Actions**:  
  - **Tests** (`.github/workflows/tests.yml`): runs `go test ./...` on every push/PR.  
  - **Lint & Format** (`.github/workflows/lint.yml`): runs `go fmt`, `go vet` (plus any configured linters) on every push/PR.

## Deployment and Infrastructure

- **Docker Compose**: Manages the multi-container environment with Go and PostgreSQL.
- **Environment Variables**: Configuration values (e.g., database URL, ports) are handled via environment variables stored in `.env` files.

## Design Decisions

- **Database**: PostgreSQL was selected due to its ACID compliance, scalability, and rich feature set for relational data storage.
- **Containerization**: Docker was used to ensure consistency across environments. It simplifies deployment and testing.
- **Testing**: Unit testing has been incorporated to ensure reliability. Functional, integration, and acceptance tests can be added as needed.


# API Endpoints

All routes are under `/V1`, so e.g. your base URL is `http://localhost:8080/V1`
(Get the Postman collection [Postman collection](https://gold-zodiac-833973.postman.co/workspace/My-Workspace~80028db3-43aa-4c5a-80c9-26d8a011a714/collection/19606323-5166da30-f0f6-4d95-843e-95103e8e440a?action=share&creator=19606323&active-environment=19606323-af0be3f3-7a82-4e50-bd3a-87bd02fc5c38))

- **POST /v1/user**  
  Create a new user.

- **DELETE /v1/user/{id}**  
  Delete a user by UUID.

- **POST /v1/post**  
  Create a new post.

- **PUT /v1/post**  
  Update an existing post (body must include `post_id`, `user_id`, `content`).

- **GET /v1/timeline?user_id={uuid}&limit={int}&before={date‑time}**  
  Fetch the authenticated user’s timeline (their followees’ posts), with optional pagination.

- **POST /v1/follow**  
  Follow another user.

- **GET /v1/followees/{id}?limit={int}**  
  List the followees of user `{id}`, up to `limit` results.

Refer to `swagger.yml` for full details on request/response schemas.

**Refer to the [`swagger.yml`](https://github.com/RomiBareiro/microblogging/blob/main/swagger.yml) for full API documentation.** 

# Test Data Initialization

When the application is started via Docker, the system automatically populates the database with sample users and posts for testing purposes. This allows you to interact with the endpoints immediately without manually creating data.

**Check this file to get preloaded data: https://github.com/RomiBareiro/microblogging/tree/main/config/db_creation**
### Preloaded Users:

Each user has a unique ID and can be used to test user-related operations (e.g., follow/delete, post creation).

### Preloaded Posts:
Each preloaded user is assigned one or more posts with content generated via a faker library. These can be accessed via `/v1/posts` and used to test listing, updating, and deleting operations.

This setup ensures the API is ready for testing right after startup and allows frontend or integration testing without additional setup steps.
