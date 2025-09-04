# TASK.md

# Build RESTful API with Node.js + MongoDB + Swagger + Docker + Nginx

## Objective

Create a RESTful API backend with full CRUD (Create, Read, Update, Delete) functionality for a sample resource. The project must include API documentation via Swagger, containerization with Docker, and an Nginx reverse proxy.

---

## Requirements

### Technology Stack

- Node.js with Express.js
- MongoDB (using Mongoose)
- Swagger (OpenAPI) for API docs
- Docker & Docker Compose
- Nginx as reverse proxy

### Functional Requirements

- CRUD endpoints for a sample resource (e.g. users)
- Input validation and error handling
- JSON responses with proper HTTP status codes
- API documentation served on `/api-docs`
- Containerized setup using Docker Compose
- Nginx proxy container forwarding to Node.js app

---

## Tasks

### 1. Project Setup

- Initialize Node.js project with Express and Mongoose
- Setup environment variables (`.env`) for DB connection, ports, etc.

### 2. Define Data Model

- Create Mongoose schema/model for chosen resource (e.g., User with `name`, `email`, `age`)

### 3. Implement API Endpoints

- POST `/api/users` - Create user
- GET `/api/users` - Get all users
- GET `/api/users/:id` - Get user by ID
- PUT `/api/users/:id` - Update user by ID
- DELETE `/api/users/:id` - Delete user by ID

### 4. Add Validation & Error Handling

- Validate request bodies on create/update
- Handle missing or invalid IDs gracefully

### 5. Swagger Documentation

- Document all endpoints with request/response schemas
- Serve Swagger UI at `/api-docs`

### 6. Dockerize Application

- Create Dockerfile for Node.js app
- Use official MongoDB image
- Setup `docker-compose.yml` to run app, DB, and Nginx containers

### 7. Configure Nginx

- Setup Nginx as reverse proxy forwarding port 80 to Node.js app port 3000
- Proxy `/api-docs` properly
- Containerize Nginx with Docker

### 8. Testing & Documentation

- Test endpoints with Postman or curl
- Write clear README with setup & run instructions

---

## Deliverables

- Source code with clean structure and modular files
- `Dockerfile`, `docker-compose.yml`, and `nginx.conf`
- Swagger documentation accessible at `/api-docs`
- README with instructions on building, running, and testing the API

---

## Optional Enhancements

- Add authentication (e.g., JWT)
- Implement request logging
- Add pagination to GET list endpoint
- Add unit and integration tests

---

# Timeline

- Project setup and model definition: 1 day
- CRUD implementation: 2 days
- Swagger docs: 1 day
- Docker and Nginx setup: 1 day
- Testing, README, and cleanup: 1 day

---

## Notes

Use environment variables for sensitive data. Ensure the API is secure and stable before deploying. Follow best practices for REST API design.

---

