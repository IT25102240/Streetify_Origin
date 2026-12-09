# Streetify

Streetify is a ride-hailing platform with a React/TypeScript frontend, Spring Boot backend, and SQL Server database.

## Requirements

- Java 17
- Node.js 20.19+ and npm
- SQL Server

The backend uses Java 17 source compatibility. Set up SQL Server and configure the database connection in `streetify-backend/src/main/resources/application.properties` before starting the backend.

## Install

From the repository root:

```powershell
npm ci
npm ci --prefix streetify-frontend
```

## Run locally

Start the backend and frontend together:

```powershell
npm run dev
```

Or run them separately:

```powershell
npm run backend
npm run frontend
```

The frontend is served at `http://localhost:5173`; the backend listens at `http://localhost:8080`. OpenAPI documentation is available at `http://localhost:8080/swagger-ui.html`.

## Build

```powershell
npm run build:frontend
npm run build:backend
```

## Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for the free portfolio-demo hosting guide.