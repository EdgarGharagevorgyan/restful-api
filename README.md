# RESTful API Boilerplate

## Setup

1. Copy `.env.example` to `.env` and update variables if needed.
2. Run locally with:
```bash
npm install
npm run dev
```

## Docker

Build and run with Docker Compose:
```bash
docker-compose up --build
```

API is available at `http://localhost:3000/api/users`  
Swagger UI docs at `http://localhost:3000/api-docs` or via Nginx proxy at `http://localhost/api-docs`.

## Project Structure

- `src/index.ts` - app entry point  
- `src/models/User.ts` - Mongoose model  
- `src/controllers/user.controller.ts` - user logic  
- `src/routes/user.routes.ts` - express routes  
- `src/config/swagger.ts` - swagger setup
