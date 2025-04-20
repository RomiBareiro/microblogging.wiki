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

The system is structured using a **Clean Architecture** approach, with clear separation between the core business logic, data access layer, and external interfaces. Below is a high-level overview:

- **Controllers** handle HTTP requests and map them to the service layer.
- **Services** implement the core business logic for handling user registrations and posts.
- **Repositories** are responsible for interacting with the database using PostgreSQL.
- **DTOs** (Data Transfer Objects) are used to encapsulate data between the layers.

### Layers

- **Domain Layer**: Contains the core business logic and domain models such as `User` and `Post`.
- **Application Layer**: Implements service interfaces and coordinates use cases like creating or deleting posts.
- **Infrastructure Layer**: Contains the implementation of repositories, database connections, and external services like logging.

## Technology Stack

- **Go**: Chosen for its simplicity, concurrency, and performance in handling HTTP requests and background tasks.
- **PostgreSQL**: A robust relational database used for storing user data and posts. The choice was made due to its reliability and rich feature set.
- **Docker**: Utilized for containerizing both the Go application and PostgreSQL database, ensuring consistent development, testing, and deployment environments.
- **Swagger**: API documentation is maintained with Swagger for easy interaction and understanding of the service endpoints.

## Deployment and Infrastructure

- **Docker Compose**: Manages the multi-container environment with Go and PostgreSQL.
- **Environment Variables**: Configuration values (e.g., database URL, ports) are handled via environment variables stored in `.env` files.

## Design Decisions

- **Database**: PostgreSQL was selected due to its ACID compliance, scalability, and rich feature set for relational data storage.
- **Containerization**: Docker was used to ensure consistency across environments. It simplifies deployment and testing.
- **Testing**: Unit testing has been incorporated to ensure reliability. Functional, integration, and acceptance tests can be added as needed.


# API Endpoints

The following are the API endpoints for the microblogging service:

- **POST /v1/user**: Creates a new user.
- **DELETE /v1/user/{id}**: Deletes a user by their ID.
- **POST /v1/posts**: Creates a new post.
- **GET /v1/timeline?user_id=&limit=&before=**: Retrieves the timeline of user's folowees with a given limit and a date limit (before)
- **PUT /v1/posts/**: Updates an existing post by its ID.
- **DELETE /v1/posts/{id}**: Deletes a post by its ID.
- **POST /v1/follow**: Allows a user to follow another user.

**Refer to the `swagger.yml` for full API documentation.**

# Test Data Initialization

When the application is started via Docker, the system automatically populates the database with sample users and posts for testing purposes. This allows you to interact with the endpoints immediately without manually creating data.

### Preloaded Users:
 Check this file to get preloaded users https://github.com/RomiBareiro/microblogging/tree/main/config/db_creation

Each user has a unique ID and can be used to test user-related operations (e.g., follow/unfollow, post creation).

### Preloaded Posts:
Each preloaded user is assigned one or more posts with content generated via a faker library. These can be accessed via `/v1/posts` and used to test listing, updating, and deleting operations.

This setup ensures the API is ready for testing right after startup and allows frontend or integration testing without additional setup steps.
