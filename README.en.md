# Weather Forecast Express API

The backend API for a weather-forecasting application, built with Express 5, TypeScript, Prisma, PostgreSQL, and Redis. It manages authentication, saved locations, weather forecasts, and the OpenWeatherMap integration.

## Introduction

The backend provides a REST API for the React frontend. PostgreSQL stores users, saved cities, and location data; Redis caches weather and city results. Google and GitHub OAuth sign-in exchange tokens through cookies.

## Key Features

- Retrieve current conditions, hourly forecasts, and multi-day forecasts by coordinates.
- Search locations with PostgreSQL full-text search.
- Save cities per user and protect authenticated routes with middleware.
- Support Google/GitHub sign-in, logout, and account deletion.
- Cache weather and city data in Redis.
- Check API and database connectivity at `/health`.

## Overall Architecture

![Weather Forecast application architecture](./docs/architecture.svg)

Main flow: frontend → Express API → OpenWeatherMap. The API uses PostgreSQL for persistent data and Redis for caching. Routes are grouped around authentication, cities, and data-deletion requests.

Example endpoints:

```text
GET    /health
GET    /api/cities/by-lat-lon/21.0285/105.8542/weather
GET    /api/cities/by-lat-lon/21.0285/105.8542/daily
GET    /api/cities/search/Hanoi
GET    /api/auth/google
```

## Installation

### Requirements

- Node.js 20+ (the Dockerfile uses Node.js 22).
- npm.
- Docker and Docker Compose, or compatible PostgreSQL 16 and Redis 7 services.
- An OpenWeatherMap API key.
- Google and/or GitHub OAuth credentials for the corresponding sign-in provider.

### Install

```bash
git clone https://github.com/quoclong20222428/weather-forecast-express.git
cd weather-forecast-express
npm ci
cp .env.example .env
```

Update `.env` for your environment before starting the API.

## Running the project

### Run the API locally

Start PostgreSQL and Redis with Docker Compose:

```bash
docker compose up -d postgres redis
```

Generate the Prisma Client, apply migrations, and start the development server:

```bash
npx prisma generate
npx prisma migrate deploy
npm run dev
```

The API listens at `http://localhost:5001` by default. Check connectivity with:

```bash
curl http://localhost:5001/health
```

### Run the full stack with Docker

After configuring `.env`, this command builds and starts the API, PostgreSQL, and Redis. The API container applies migrations on startup.

```bash
docker compose up -d --build
```

Other commands:

```bash
npm run build
npm start
npm run seed
```

`npm run seed` requires the location data file described in the development documentation; location search needs this data.

## Environment configuration

Key `.env` variables:

| Variable | Purpose |
|---|---|
| `PORT` | HTTP port; defaults to `5001`. |
| `DATABASE_URL` | PostgreSQL connection string used by Prisma. |
| `PG_USER`, `PG_PASSWORD`, `PG_DATABASE` | PostgreSQL settings used by Docker Compose. |
| `REDIS_URL` | Redis connection string, for example `redis://localhost:6379`. |
| `CORS_ORIGIN` | Comma-separated list of allowed frontend origins. |
| `CLIENT_URL` | Frontend URL used for OAuth redirects. |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Strong, separate secrets for access and refresh tokens. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` | Google OAuth configuration. |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_CALLBACK_URL` | GitHub OAuth configuration. |
| `OW_API_KEY`, `OW_BASE_URL` | OpenWeatherMap API key and base URL. |

Local development example:

```env
PORT=5001
DATABASE_URL=postgresql://weather_user:change-me@localhost:5432/weather_forecast?schema=public
REDIS_URL=redis://localhost:6379
CORS_ORIGIN=http://localhost:5173
CLIENT_URL=http://localhost:5173
```

Use unique JWT secrets and never commit `.env`, API keys, or OAuth secrets. When running with Docker Compose, internal services use the `postgres` and `redis` hostnames.

## Folder structure

```text
weather-forecast-express/
├── docs/                   # Documentation and architecture diagram
├── prisma/
│   ├── migrations/         # Database migrations
│   ├── seeds/              # Seed scripts and data
│   └── schema.prisma       # Prisma data model
├── public/                 # Static API files
├── src/
│   ├── config/             # Database and Passport
│   ├── controllers/        # HTTP handlers by module
│   ├── middleware/         # Auth, cache, logging, and errors
│   ├── routes/             # Auth, city, and data-deletion routes
│   ├── services/           # Business logic and weather integration
│   └── utils/              # Redis and shared utilities
├── .env.example
├── docker-compose.yml
└── package.json
```

## Contribution guidelines

1. Open an issue before larger changes and use a separate branch for each contribution.
2. Follow the existing module structure; update documentation when APIs or configuration change.
3. Before opening a pull request, run:

   ```bash
   npx prisma generate
   npm run build
   ```

4. Describe the change, verification steps, and any related migrations in the pull request.

## License

This project is released under the [MIT License](./LICENSE).

## Roadmap

The following are proposed areas of work, not release commitments:

- Expand automated coverage for routes, authentication, and data integrations.
- Add testable API documentation with request and response examples.
- Improve production visibility into errors, caching, and search performance.
