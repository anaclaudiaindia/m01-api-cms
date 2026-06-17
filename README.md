# CMS Headless API

A RESTful headless CMS API built with Laravel 11, designed to manage content
(posts, categories, authors) and deliver it through a clean, well-structured API.

This project is part of a 12-month study plan to become a Senior PHP Architect
with AI expertise. The focus of Month 1 is mastering advanced Laravel internals
and architectural patterns.

---

## 🎯 Learning Objectives

- Service Container — manual and automatic binding, contextual binding
- Repository Pattern — abstracting data access behind interfaces
- Service Layer — separating business logic from controllers
- Custom Facades — creating expressive, testable abstractions
- Eloquent Macros — extending the query builder
- Testing — 80%+ coverage with Pest PHP

---

## 🛠️ Tech Stack

| Layer          | Technology               |
|----------------|--------------------------|
| Language       | PHP 8.4                  |
| Framework      | Laravel 11               |
| Database       | MySQL 8.0                |
| Cache / Queue  | Redis 7.2                |
| Web Server     | Nginx (Alpine)           |
| Containers     | Docker + Docker Compose  |
| Testing        | Pest PHP                 |

---

## 📦 Features

- Posts — create, read, update, delete
- Categories — organize content by category
- Authors — manage content authors
- Authentication — API tokens via Laravel Sanctum
- Repository Pattern — all data access through interfaces
- Service Layer — business logic isolated from HTTP layer

---

## 🏗️ Architecture

app/

├── Contracts/          # Interfaces (Repository contracts)

├── Repositories/       # Eloquent implementations

├── Services/           # Business logic

├── Facades/            # Custom Laravel Facades

├── Http/

│   ├── Controllers/    # Thin controllers — delegate to Services

│   └── Requests/       # Form Request validation

└── Models/             # Eloquent models

---

## 🚀 Getting Started

### Requirements

- Docker
- Docker Compose

### Setup

```bash
git clone git@github.com:anaclaudiaindia/m01-api-cms.git
cd m01-api-cms

cp .env.example .env

docker-compose up -d --build

docker-compose exec php php artisan key:generate
docker-compose exec php php artisan migrate --seed
```

API will be available at `http://localhost`

---

## 🧪 Running Tests

```bash
docker-compose exec php php artisan test
```

With coverage report:

```bash
docker-compose exec php php artisan test --coverage
```

---

## 📡 API Endpoints

| Method | Endpoint              | Description        |
|--------|-----------------------|--------------------|
| GET    | /api/posts            | List all posts     |
| POST   | /api/posts            | Create a post      |
| GET    | /api/posts/{id}       | Get a post         |
| PUT    | /api/posts/{id}       | Update a post      |
| DELETE | /api/posts/{id}       | Delete a post      |
| GET    | /api/categories       | List categories    |
| POST   | /api/categories       | Create a category  |
| GET    | /api/authors          | List authors       |
| POST   | /api/authors          | Create an author   |

---

## 📁 Project Structure
m01-api-cms/

├── app/

├── docker/

│   ├── nginx/

│   │   └── default.conf

│   └── php/

│       └── Dockerfile

├── docker-compose.yml

├── .env.example

└── README.md

---

## 👩‍💻 Author

**Anacláudia**
[github.com/anaclaudiaindia](https://github.com/anaclaudiaindia)

---

## 📄 License

MIT