# HonestBiteAPI

REST API behind [HonestBite](https://github.com/Epyke/HonestBite), a mobile app for finding restaurants and reading honest reviews. It handles accounts, restaurants, categories, opening hours, menus, ratings and favourites.

![Example requests against the API](docs/screenshots/requests.png)

*Example requests, running locally with demo data.*

## Features

- Registration and login with BCrypt-hashed passwords and stateless JWT authentication
- Restaurant listing, details and search by name or category
- Restaurant creation with cover and menu images uploaded to Cloudinary
- Opening hours with several intervals per day
- Ratings, with the average score calculated for each restaurant
- Favourites per user

## Tech stack

Java 21 · Spring Boot 4 · Spring Security · Spring Data JPA · PostgreSQL 18 · JJWT · Cloudinary · Docker · GitHub Actions

## Endpoints

| Method | Path | Auth | Description |
| --- | --- | :-: | --- |
| POST | `/api/users/register` | | Create an account |
| POST | `/api/users/login` | | Log in and receive a JWT |
| GET | `/api/restaurants` | | List restaurants |
| GET | `/api/restaurants/{id}` | | Details, schedule, reviews and menus |
| GET | `/api/restaurants/search?name=&categoryId=` | | Search restaurants |
| POST | `/api/restaurants` | ✔ | Create a restaurant (multipart: `data`, `coverImg`, `menus`) |
| GET | `/api/categories` | | List categories |
| POST | `/api/ratings` | ✔ | Rate a restaurant |
| GET | `/api/favorites/user/{userId}` | ✔ | List a user's favourites |
| GET | `/api/favorites/user/{userId}/status/{restaurantId}` | ✔ | Check whether a restaurant is a favourite |
| POST | `/api/favorites/user/{userId}/toggle/{restaurantId}` | ✔ | Add or remove a favourite |

Authenticated requests need the header `Authorization: Bearer <token>`.

## Running with Docker

```bash
git clone https://github.com/Epyke/HonestBiteAPI.git
cd HonestBiteAPI
cp .env.example .env   # then fill in the values
docker compose up -d --build
```

The API is served at `http://localhost:8080`. Hibernate creates the tables on first start. Weekdays and categories have no endpoint for creating them, so add them once:

```sql
INSERT INTO days_of_week (id, pt_name, en_name) VALUES
  (1,'Segunda','Monday'), (2,'Terça','Tuesday'), (3,'Quarta','Wednesday'),
  (4,'Quinta','Thursday'), (5,'Sexta','Friday'), (6,'Sábado','Saturday'), (7,'Domingo','Sunday');

INSERT INTO categories (label, value, color) VALUES
  ('Todos','todos','#9ca3af'), ('Portuguesa','portuguesa','#ea580c'), ('Italiana','italiana','#dc2626');
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | PostgreSQL database and credentials |
| `JWT_SECRET` | Base64 secret used to sign tokens |
| `CLOUDINARY_API_SECRET` | Image uploads |
| `CORS_ALLOWED_ORIGINS` | Optional comma-separated list of allowed origins (add it to the `app` service in `docker-compose.yml`) |

## Project structure

The code is organised by feature (`user`, `restaurant`, `category`, `rating`, `favorite`, `ophour`, `menu`…), each with its own controller, service, DTO, entity and repository where needed. Shared configuration is in `_configuration`, and JWT handling is in `auth`.
