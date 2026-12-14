
# Secure NestJS API with Prisma & PostgreSQL

Production-ready NestJS application with Prisma ORM, comprehensive security features, structured logging, and rate limiting.

## 🔒 Security Features

### ✅ Fully Implemented

* **Helmet** - Security headers (CSP, HSTS, XSS Protection, etc.)
* **CORS** - Configurable origin whitelist with credentials
* **Rate Limiting** - Throttler with multiple time windows (short/medium/long)
* **CSRF Protection** - Optional cookie-based CSRF tokens
* **Input Validation** - Class-validator with whitelist and sanitization
* **Structured Logging** - Pino logger with request/response tracking
* **Error Handling** - Global exception filter with Prisma error handling
* **Request Size Limits** - 10MB limit
* **Compression** - Response compression
* **Environment Validation** - Joi schema validation

## 🗄️ Database

* **Prisma ORM** - Type-safe database client
* **PostgreSQL** - Production-grade relational database
* **Migrations** - Version-controlled schema changes
* **Seeding** - Sample data for development

## 📁 Project Structure

```
├── prisma/
│   ├── schema.prisma          # Database schema
│   └── seed.ts                # Database seeding
├── src/
│   ├── main.ts                # Application entry with security
│   ├── app.module.ts          # Root module
│   ├── prisma/
│   │   ├── prisma.module.ts   # Prisma module
│   │   └── prisma.service.ts  # Database service
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts   # CRUD with Prisma
│   │   ├── users.module.ts
│   │   └── dto/
│   │       ├── create-user.dto.ts
│   │       └── update-user.dto.ts
│   ├── common/
│   │   ├── filters/
│   │   │   └── global-exception.filter.ts
│   │   └── interceptors/
│   │       └── logging.interceptor.ts
│   ├── config/
│   │   └── env.validation.ts
│   └── health/
│       └── health.controller.ts
├── package.json
├── tsconfig.json
├── .env.example
└── docker-compose.yml
```

## 🚀 Quick Start

### 1. Prerequisites

* Node.js 18+
* PostgreSQL 14+ (or use Docker)

### 2. Installation

```bash
# Install dependencies
npm install

# Copy environment file
cp .env.example .env
```

### 3. Database Setup

**Option A: Using Docker (Recommended)**

```bash
# Start PostgreSQL
docker-compose up -d

# Database will be available at localhost:5432
```

**Option B: Local PostgreSQL**

```bash
# Create database
createdb nestjs_prisma

# Or using psql
psql -U postgres
CREATE DATABASE nestjs_prisma;
```

### 4. Configure Environment

Edit `.env` file:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/nestjs_prisma?schema=public"
COOKIE_SECRET=your-super-secret-cookie-key-min-32-characters-long
```

### 5. Run Prisma Migrations

```bash
# Generate Prisma Client
npm run prisma:generate

# Run migrations
npm run prisma:migrate

# (Optional) Seed database with sample data
npm run prisma:seed
```

### 6. Start the Application

```bash
# Development
npm run start:dev

# Production
npm run build
npm run start:prod
```

**Access:**

* API: http://localhost:3000/api
* Swagger Docs: http://localhost:3000/api/docs
* Health Check: http://localhost:3000/health

## 📚 API Endpoints

### Users

#### Create User

```bash
POST /api/users
Content-Type: application/json

{
  "email": "user@example.com",
  "name": "John Doe",
  "role": "user",
  "isActive": true
}
```

#### Get All Users (Paginated)

```bash
GET /api/users?page=1&limit=10
```

Response:

```json
{
  "data": [
    {
      "id": 1,
      "email": "user@example.com",
      "name": "John Doe",
      "role": "user",
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  ],
  "meta": {
    "total": 100,
    "page": 1,
    "limit": 10,
    "totalPages": 10
  }
}
```

#### Get User by ID

```bash
GET /api/users/:id
```

#### Update User

```bash
PATCH /api/users/:id
Content-Type: application/json

{
  "name": "Jane Doe",
  "isActive": false
}
```

#### Delete User

```bash
DELETE /api/users/:id
```

#### Get User Count

```bash
GET /api/users/stats/count
```

### Health Check

```bash
GET /health
```

Response:

```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "uptime": 123.45,
  "environment": "development",
  "database": "connected"
}
```

## 🔧 Prisma Commands

```bash
# Generate Prisma Client (run after schema changes)
npm run prisma:generate

# Create migration
npm run prisma:migrate

# Deploy migrations (production)
npm run prisma:deploy

# Open Prisma Studio (database GUI)
npm run prisma:studio

# Seed database
npm run prisma:seed
```

## 🛡️ Security Configuration

### Rate Limiting

Configure in `app.module.ts`:

```typescript
ThrottlerModule.forRoot([
  { name: 'short', ttl: 1000, limit: 10 },    // 10 req/sec
  { name: 'medium', ttl: 60000, limit: 100 }, // 100 req/min
  { name: 'long', ttl: 3600000, limit: 1000 } // 1000 req/hour
])
```

### CSRF Protection

Enable in `.env`:

```env
CSRF_ENABLED=true
```

### CORS

Update `ALLOWED_ORIGINS` in `.env`:

```env
ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com
```

## 🗄️ Database Schema

The default schema includes a User model:

```prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  isActive  Boolean  @default(true)
  role      String   @default("user")
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([email])
  @@map("users")
}
```

### Adding New Models

1. Edit `prisma/schema.prisma`
2. Run `npm run prisma:migrate`
3. Prisma Client will be auto-generated

Example - Add Post model:

```prisma
model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  authorId  Int
  author    User     @relation(fields: [authorId], references: [id])
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([authorId])
  @@map("posts")
}
```

## 🐳 Docker Support

```bash
# Start PostgreSQL + PgAdmin
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f
```

**PgAdmin Access:**

* URL: http://localhost:5050
* Email: admin@admin.com
* Password: admin

## 📊 Logging

Structured logging with Pino includes:

* Request/response details
* Response time
* Status codes
* User agent
* IP address
* Prisma queries (development)

## 🧪 Testing

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## 🔍 Error Handling

Global exception filter handles:

* HTTP exceptions
* Prisma errors (P2002, P2025, P2003, etc.)
* Validation errors
* Unexpected errors

Example Prisma error handling:

* `P2002`: Unique constraint violation → 409 Conflict
* `P2025`: Record not found → 404 Not Found
* `P2003`: Foreign key violation → 400 Bad Request

## 📝 Environment Variables

| Variable        | Description           | Required | Default        |
| --------------- | --------------------- | -------- | -------------- |
| NODE_ENV        | Environment           | No       | development    |
| PORT            | Server port           | No       | 3000           |
| HOST            | Server host           | No       | 0.0.0.0        |
| DATABASE_URL    | PostgreSQL connection | Yes      | -              |
| ALLOWED_ORIGINS | CORS origins          | No       | localhost:3000 |
| COOKIE_SECRET   | Cookie signing        | Yes      | -              |
| CSRF_ENABLED    | Enable CSRF           | No       | false          |
| THROTTLE_TTL    | Rate limit window     | No       | 60             |
| THROTTLE_LIMIT  | Rate limit count      | No       | 10             |

## 🚀 Production Checklist

* [ ] Generate strong `COOKIE_SECRET` (32+ chars)
* [ ] Set `NODE_ENV=production`
* [ ] Configure `DATABASE_URL` with production credentials
* [ ] Update `ALLOWED_ORIGINS` with real domains
* [ ] Enable SSL for database connection
* [ ] Run `npm run prisma:deploy` (not migrate)
* [ ] Set up database backups
* [ ] Configure monitoring and logging
* [ ] Enable CSRF if using cookies
* [ ] Set up CI/CD pipeline
* [ ] Run `npm audit` and fix vulnerabilities
* [ ] Configure firewall rules
* [ ] Set up health check monitoring

## 🐛 Troubleshooting

### Prisma Client not generated

```bash
npm run prisma:generate
```

### Database connection failed

```bash
# Check PostgreSQL is running
docker-compose ps

# Verify DATABASE_URL in .env
# Restart database
docker-compose restart postgres
```

### Migration errors

```bash
# Reset database (development only!)
npx prisma migrate reset

# Create new migration
npm run prisma:migrate
```

## 📖 Resources

* [Prisma Documentation](https://www.prisma.io/docs)
* [NestJS Documentation](https://docs.nestjs.com/)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [Pino Logger](https://github.com/pinojs/pino)
* [Helmet.js](https://helmetjs.github.io/)

## 📝 License

MIT

Built by [Waseem Anjum](https://fabwaseem.com).
