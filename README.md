# Finance Manager

A web application for personal finance management. Track income and expenses, visualize monthly balances, categorize transactions, and manage budgets.

## Features

- Income and expense tracking with customizable categories
- Dashboard with monthly summary and charts
- Budget management per category
- Transaction history with filters and search
- User authentication with JWT
- Real bank account integration via Nordigen (PSD2)

## Tech Stack

### Frontend
- **Angular 17+** with modular architecture and Angular Signals for state management
- **Angular Material** as the UI component library
- **NGX-Charts** for data visualization and charts
- **HttpClient + RxJS** for API communication

### Backend
- **Kotlin + Spring Boot 3** as the main framework
- **Spring Security + JWT** for authentication and authorization
- **Exposed ORM** for database access
- **Nordigen** for open banking integration (PSD2)

### Database
- **PostgreSQL** as the primary database
- **Flyway** for schema migrations
- **Redis** for session caching

### Infrastructure
- **Docker** for containers and reproducible local environment
- **Kubernetes** for container orchestration in production

## Prerequisites

- **Frontend:** Node.js 18+ and npm
- **Backend:** JDK 21+, Maven
- **Database:** PostgreSQL 15+ and Redis
- **Other:** Docker (optional, for full local environment)

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/finance-manager.git
cd finance-manager
```

### 2. Set up the database

Create a PostgreSQL database:

```sql
CREATE DATABASE finance_manager;
```

### 3. Configure the backend

Copy the environment file and fill in the values:

```bash
cd backend
cp .env.example .env
```

Required variables in `.env`:

```
DB_URL=jdbc:postgresql://localhost:5432/finance_manager
DB_USERNAME=your_username
DB_PASSWORD=your_password
JWT_SECRET=your_jwt_secret
REDIS_URL=redis://localhost:6379
NORDIGEN_SECRET_ID=your_secret_id
NORDIGEN_SECRET_KEY=your_secret_key
```

Start the server:

```bash
./mvnw spring-boot:run
```

The backend will be available at `http://localhost:8080`.

### 4. Configure the frontend

```bash
cd frontend
npm install
cp .env.example .env
```

Required variables in `.env`:

```
API_URL=http://localhost:8080
```

Start the development server:

```bash
npm start
```

The application will be available at `http://localhost:4200`.

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Starts the development server |
| `npm run build` | Builds the app for production |
| `npm test` | Runs unit tests |
| `./mvnw spring-boot:run` | Starts the backend locally |
| `./mvnw test` | Runs backend tests |
| `./mvnw package` | Builds the production JAR |

## Project Structure

```
finance-manager/
├── frontend/          # Web application
│   ├── src/
│   └── ...
├── backend/           # REST API
│   ├── src/
│   └── ...
└── docker-compose.yml # Full local environment
```

## Docker Environment

To spin up the full environment with a single command:

```bash
docker-compose up
```

This starts the frontend, backend, PostgreSQL, and Redis with the default configuration.

## Contributing

1. Create a branch from `main`: `git checkout -b feature/feature-name`
2. Commit your changes: `git commit -m "feat: description"`
3. Open a pull request against `main`

This project follows [Conventional Commits](https://www.conventionalcommits.org/).

## License

MIT
