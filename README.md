# RustLite API

A full-stack user management system built with Rust, PostgreSQL, TypeScript, Next.js, and Tailwind CSS.  
Minimal, performant, and fully containerized with Docker.

## 🛠️ Tech Stack

**Backend**:
- Rust (custom HTTP server, no web framework)
- PostgreSQL (persistent storage)
- Serde (serialization)
- TCP sockets via `std::net`

**Frontend**:
- React + Next.js (TypeScript)
- Tailwind CSS

**Deployment**:
- Docker
- docker-compose

---

## 🚀 Features

- Pure Rust backend using raw TCP sockets (`std::net::TcpListener`)
- Manual routing and request parsing (no Actix, no Rocket)
- Full CRUD for user data (name, email)
- PostgreSQL DB with table auto-creation
- RESTful JSON API with CORS headers
- Dockerized frontend + backend
- Clean Tailwind-based UI in Next.js

---

## 🧪 Endpoints

| Method | Route                | Description         |
|--------|----------------------|---------------------|
| GET    | `/api/rust/users`    | Get all users       |
| GET    | `/api/rust/users/:id`| Get user by ID      |
| POST   | `/api/rust/users`    | Create new user     |
| PUT    | `/api/rust/users/:id`| Update existing user|
| DELETE | `/api/rust/users/:id`| Delete user         |

---

## 🐳 Run with Docker

```bash
# Clone the repo
git clone https://github.com/your-username/rustlite-api.git
cd rustlite-api

# Start services
docker compose up --d
