# Setup and Configuration Guides
## Multi-Tenant Retail Website Framework

**Version:** 1.0  
**Date:** February 9, 2026

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Initial Setup](#2-initial-setup)
3. [Backend Setup](#3-backend-setup)
4. [Frontend Setup](#4-frontend-setup)
5. [Database Configuration](#5-database-configuration)
6. [Environment Variables](#6-environment-variables)
7. [Development Workflow](#7-development-workflow)
8. [Production Deployment](#8-production-deployment)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. Prerequisites

### 1.1 Required Software

Install the following software before starting:

| Software | Version | Download Link | Purpose |
|----------|---------|---------------|---------|
| **Node.js** | 20.x LTS | https://nodejs.org | Runtime environment |
| **pnpm** | 8.x+ | `npm install -g pnpm` | Package manager |
| **PostgreSQL** | 15+ | https://postgresql.org | Database |
| **Redis** | 7+ | https://redis.io | Caching |
| **Git** | Latest | https://git-scm.com | Version control |
| **Docker** | Latest | https://docker.com | Containerization (optional) |
| **VS Code** | Latest | https://code.visualstudio.com | IDE (recommended) |

### 1.2 System Requirements

**Minimum:**
- RAM: 8GB
- Storage: 20GB free space
- OS: macOS, Linux, or Windows 10/11 with WSL2

**Recommended:**
- RAM: 16GB
- Storage: 50GB free space
- SSD for better performance

### 1.3 VS Code Extensions (Recommended)

```bash
# Install recommended extensions
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension bradlc.vscode-tailwindcss
code --install-extension prisma.prisma
code --install-extension ms-vscode.vscode-typescript-next
```

Or create `.vscode/extensions.json`:
```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "prisma.prisma",
    "ms-vscode.vscode-typescript-next"
  ]
}
```

---

## 2. Initial Setup

### 2.1 Clone Repository

```bash
# Clone the repository
git clone https://github.com/your-org/retail-framework.git
cd retail-framework

# Create your feature branch
git checkout -b feature/your-feature-name
```

### 2.2 Install pnpm (if not installed)

```bash
# Install pnpm globally
npm install -g pnpm

# Verify installation
pnpm --version  # Should show 8.x or higher
```

### 2.3 Install Dependencies

```bash
# Install all workspace dependencies
pnpm install

# This will install dependencies for:
# - Backend (NestJS)
# - Frontend (Next.js)
# - Shared packages
```

### 2.4 Set Up Git Hooks (Optional but Recommended)

```bash
# Install husky for git hooks
pnpm add -D husky

# Initialize husky
npx husky install

# Add pre-commit hook
npx husky add .husky/pre-commit "pnpm lint-staged"
```

Create `.lintstagedrc.js`:
```javascript
module.exports = {
  '*.{js,jsx,ts,tsx}': ['eslint --fix', 'prettier --write'],
  '*.{json,md,yml}': ['prettier --write'],
};
```

---

## 3. Backend Setup

### 3.1 Navigate to Backend Directory

```bash
cd apps/backend
```

### 3.2 Environment Variables

Create `.env` file from template:

```bash
cp .env.example .env
```

Edit `.env` file:

```bash
# Application
NODE_ENV=development
PORT=4000
API_VERSION=v1

# Database
DATABASE_URL="postgresql://postgres:password@localhost:5432/retail_framework?schema=public"
DATABASE_POOL_SIZE=10

# Redis
REDIS_URL="redis://localhost:6379"
REDIS_TTL=3600

# JWT
JWT_SECRET="your-super-secret-jwt-key-change-this-in-production"
JWT_ACCESS_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d

# Email (SendGrid example)
EMAIL_SERVICE=sendgrid
EMAIL_API_KEY=your-sendgrid-api-key
EMAIL_FROM=noreply@yourapp.com

# Storage (Local for development)
STORAGE_TYPE=local  # or 's3'
STORAGE_PATH=./uploads
# For S3:
# S3_BUCKET=your-bucket-name
# S3_REGION=us-east-1
# S3_ACCESS_KEY=your-access-key
# S3_SECRET_KEY=your-secret-key

# Monitoring (optional for dev)
SENTRY_DSN=
```

### 3.3 Install PostgreSQL

#### macOS (using Homebrew):
```bash
brew install postgresql@15
brew services start postgresql@15

# Create database
createdb retail_framework
```

#### Ubuntu/Debian:
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create database and user
sudo -u postgres psql
CREATE DATABASE retail_framework;
CREATE USER retail_user WITH PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE retail_framework TO retail_user;
\q
```

#### Windows:
Download installer from https://www.postgresql.org/download/windows/

### 3.4 Install Redis

#### macOS:
```bash
brew install redis
brew services start redis
```

#### Ubuntu/Debian:
```bash
sudo apt install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

#### Windows:
Download from https://github.com/microsoftarchive/redis/releases

### 3.5 Run Database Migrations

Using Prisma:

```bash
# Generate Prisma Client
npx prisma generate

# Run migrations
npx prisma migrate dev --name initial_schema

# Seed database (optional)
npx prisma db seed
```

### 3.6 Start Backend Development Server

```bash
# Development mode with hot reload
pnpm run start:dev

# Production mode
pnpm run build
pnpm run start:prod

# Debug mode
pnpm run start:debug
```

The backend should now be running at http://localhost:4000

### 3.7 Verify Backend Setup

```bash
# Check health endpoint
curl http://localhost:4000/health

# Should return:
# {"status":"ok","timestamp":"...","uptime":...}

# Check API documentation
# Open browser: http://localhost:4000/api
```

---

## 4. Frontend Setup

### 4.1 Navigate to Frontend Directory

```bash
cd apps/frontend
```

### 4.2 Environment Variables

Create `.env.local` file:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```bash
# API
NEXT_PUBLIC_API_URL=http://localhost:4000/api
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# Google reCAPTCHA (get from https://www.google.com/recaptcha)
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=your-site-key
RECAPTCHA_SECRET_KEY=your-secret-key

# Google Maps (optional, get from https://console.cloud.google.com)
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your-maps-api-key

# Analytics (optional)
NEXT_PUBLIC_GA_TRACKING_ID=

# Feature Flags (for development)
NEXT_PUBLIC_ENABLE_PRODUCTS=false
NEXT_PUBLIC_ENABLE_ANALYTICS=false
```

### 4.3 Start Frontend Development Server

```bash
# Development mode
pnpm run dev

# Build for production
pnpm run build

# Start production server
pnpm run start

# Lint code
pnpm run lint
```

The frontend should now be running at http://localhost:3000

### 4.4 Verify Frontend Setup

Open browser and navigate to:
- http://localhost:3000 (Home page)
- http://localhost:3000/about (About page)
- http://localhost:3000/contact (Contact page)

---

## 5. Database Configuration

### 5.1 Prisma Schema

Located at `apps/backend/prisma/schema.prisma`

**Basic structure:**

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String   @id @default(uuid())
  email         String   @unique
  passwordHash  String   @map("password_hash")
  firstName     String?  @map("first_name")
  lastName      String?  @map("last_name")
  role          String
  isActive      Boolean  @default(true) @map("is_active")
  tenantId      String?  @map("tenant_id")
  tenant        Tenant?  @relation(fields: [tenantId], references: [id])
  createdAt     DateTime @default(now()) @map("created_at")
  updatedAt     DateTime @updatedAt @map("updated_at")

  @@map("users")
}

model Tenant {
  id           String   @id @default(uuid())
  slug         String   @unique
  companyName  String   @map("company_name")
  email        String
  schemaName   String   @unique @map("schema_name")
  status       String   @default("active")
  settings     Json     @default("{}")
  users        User[]
  createdAt    DateTime @default(now()) @map("created_at")
  updatedAt    DateTime @updatedAt @map("updated_at")

  @@map("tenants")
}
```

### 5.2 Creating Migrations

```bash
# Create a new migration
npx prisma migrate dev --name add_user_fields

# Reset database (WARNING: deletes all data)
npx prisma migrate reset

# Deploy migrations to production
npx prisma migrate deploy
```

### 5.3 Prisma Studio (Database GUI)

```bash
# Open Prisma Studio
npx prisma studio

# Accessible at http://localhost:5555
```

### 5.4 Database Seeding

Create `prisma/seed.ts`:

```typescript
import { PrismaClient } from '@prisma/client';
import * as bcrypt from 'bcrypt';

const prisma = new PrismaClient();

async function main() {
  // Create super admin user
  const passwordHash = await bcrypt.hash('admin123', 10);
  
  const admin = await prisma.user.upsert({
    where: { email: 'admin@example.com' },
    update: {},
    create: {
      email: 'admin@example.com',
      passwordHash,
      firstName: 'Super',
      lastName: 'Admin',
      role: 'super_admin',
    },
  });

  console.log('Created admin user:', admin);

  // Create demo tenant
  const tenant = await prisma.tenant.upsert({
    where: { slug: 'demo' },
    update: {},
    create: {
      slug: 'demo',
      companyName: 'Demo Store',
      email: 'demo@example.com',
      schemaName: 'tenant_demo',
      settings: {
        theme_primary_color: '#3B82F6',
        site_title: 'Demo Store',
      },
    },
  });

  console.log('Created demo tenant:', tenant);
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

Add to `package.json`:

```json
{
  "prisma": {
    "seed": "ts-node prisma/seed.ts"
  }
}
```

Run seed:

```bash
npx prisma db seed
```

---

## 6. Environment Variables

### 6.1 Backend Environment Variables

Complete `.env` reference:

```bash
# ===================
# Application
# ===================
NODE_ENV=development           # development | production | test
PORT=4000                      # Server port
API_VERSION=v1                 # API version prefix

# ===================
# Database
# ===================
DATABASE_URL="postgresql://user:password@localhost:5432/dbname"
DATABASE_POOL_SIZE=10          # Connection pool size
DATABASE_SSL=false             # Enable SSL (true for production)

# ===================
# Redis Cache
# ===================
REDIS_URL="redis://localhost:6379"
REDIS_TTL=3600                 # Default TTL in seconds
REDIS_PASSWORD=                # Redis password (if set)

# ===================
# Authentication
# ===================
JWT_SECRET="change-this-secret-key"
JWT_ACCESS_EXPIRATION=15m      # Access token expiration
JWT_REFRESH_EXPIRATION=7d      # Refresh token expiration
BCRYPT_ROUNDS=10               # Password hashing rounds

# ===================
# Email Service
# ===================
EMAIL_SERVICE=sendgrid         # sendgrid | ses | smtp
EMAIL_FROM="noreply@example.com"

# SendGrid
EMAIL_API_KEY=your-sendgrid-api-key

# AWS SES (alternative)
# AWS_REGION=us-east-1
# AWS_ACCESS_KEY_ID=your-access-key
# AWS_SECRET_ACCESS_KEY=your-secret-key

# SMTP (alternative)
# SMTP_HOST=smtp.gmail.com
# SMTP_PORT=587
# SMTP_USER=your-email@gmail.com
# SMTP_PASS=your-password

# ===================
# File Storage
# ===================
STORAGE_TYPE=local             # local | s3

# Local Storage
STORAGE_PATH=./uploads

# AWS S3 (if using)
# S3_BUCKET=your-bucket-name
# S3_REGION=us-east-1
# S3_ACCESS_KEY=your-access-key
# S3_SECRET_KEY=your-secret-key
# S3_ENDPOINT=                 # Custom endpoint (for DigitalOcean Spaces, etc.)

# ===================
# Security
# ===================
ALLOWED_ORIGINS="http://localhost:3000,http://localhost:3001"
RATE_LIMIT_WINDOW=15           # Rate limit window (minutes)
RATE_LIMIT_MAX=100             # Max requests per window
FILE_SIZE_LIMIT=5242880        # 5MB in bytes

# ===================
# Monitoring
# ===================
SENTRY_DSN=                    # Sentry error tracking
LOG_LEVEL=debug                # error | warn | info | debug

# ===================
# Feature Flags
# ===================
ENABLE_SWAGGER=true            # Enable API documentation
ENABLE_PRODUCTS=false          # Enable products module
```

### 6.2 Frontend Environment Variables

Complete `.env.local` reference:

```bash
# ===================
# API Configuration
# ===================
NEXT_PUBLIC_API_URL=http://localhost:4000/api
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# ===================
# Third-Party Services
# ===================
# Google reCAPTCHA
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=your-site-key
RECAPTCHA_SECRET_KEY=your-secret-key

# Google Maps
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your-maps-key

# Google Analytics
NEXT_PUBLIC_GA_TRACKING_ID=UA-XXXXXXXXX-X

# ===================
# Feature Flags
# ===================
NEXT_PUBLIC_ENABLE_PRODUCTS=false
NEXT_PUBLIC_ENABLE_ANALYTICS=false
NEXT_PUBLIC_ENABLE_CHAT=false

# ===================
# Build Configuration
# ===================
NEXT_TELEMETRY_DISABLED=1      # Disable Next.js telemetry
ANALYZE=false                  # Enable bundle analyzer
```

### 6.3 Environment Variable Validation

Create validation schemas:

**Backend (`config/validation.schema.ts`):**
```typescript
import * as Joi from 'joi';

export const validationSchema = Joi.object({
  NODE_ENV: Joi.string()
    .valid('development', 'production', 'test')
    .default('development'),
  PORT: Joi.number().default(4000),
  DATABASE_URL: Joi.string().required(),
  REDIS_URL: Joi.string().required(),
  JWT_SECRET: Joi.string().required().min(32),
  EMAIL_FROM: Joi.string().email().required(),
});
```

**Frontend (optional with Zod):**
```typescript
import { z } from 'zod';

const envSchema = z.object({
  NEXT_PUBLIC_API_URL: z.string().url(),
  NEXT_PUBLIC_RECAPTCHA_SITE_KEY: z.string().optional(),
});

export const env = envSchema.parse(process.env);
```

---

## 7. Development Workflow

### 7.1 Running the Full Stack

**Option 1: Separate Terminals**

Terminal 1 - Backend:
```bash
cd apps/backend
pnpm run start:dev
```

Terminal 2 - Frontend:
```bash
cd apps/frontend
pnpm run dev
```

Terminal 3 - Database GUI (optional):
```bash
cd apps/backend
npx prisma studio
```

**Option 2: Docker Compose**

Create `docker-compose.dev.yml`:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: retail_framework
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  postgres-data:
  redis-data:
```

Start services:
```bash
docker-compose -f docker-compose.dev.yml up -d
```

### 7.2 Code Quality Checks

```bash
# Run linter
pnpm run lint

# Fix linting issues
pnpm run lint:fix

# Format code
pnpm run format

# Type check
pnpm run type-check
```

### 7.3 Testing

**Backend:**
```bash
cd apps/backend

# Unit tests
pnpm run test

# E2E tests
pnpm run test:e2e

# Test coverage
pnpm run test:cov

# Watch mode
pnpm run test:watch
```

**Frontend:**
```bash
cd apps/frontend

# Unit tests
pnpm run test

# E2E tests (Playwright)
pnpm run test:e2e

# Watch mode
pnpm run test:watch
```

### 7.4 Database Management

```bash
# Create migration
npx prisma migrate dev --name migration_name

# Reset database
npx prisma migrate reset

# Seed database
npx prisma db seed

# Open Prisma Studio
npx prisma studio

# Pull schema from database
npx prisma db pull

# Push schema to database
npx prisma db push
```

### 7.5 Git Workflow

```bash
# Create feature branch
git checkout -b feature/your-feature

# Make changes and commit
git add .
git commit -m "feat: add new feature"

# Push to remote
git push origin feature/your-feature

# Create pull request on GitHub

# After review, merge to main
# Delete feature branch
git branch -d feature/your-feature
```

**Commit Message Convention:**
```
feat: new feature
fix: bug fix
docs: documentation
style: formatting
refactor: code restructuring
test: adding tests
chore: maintenance
```

---

## 8. Production Deployment

### 8.1 Pre-Deployment Checklist

- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Database migrations ready
- [ ] SSL certificates obtained
- [ ] Domain/DNS configured
- [ ] Backup strategy in place
- [ ] Monitoring setup
- [ ] Performance tested

### 8.2 Build for Production

**Backend:**
```bash
cd apps/backend

# Install production dependencies only
pnpm install --prod

# Build
pnpm run build

# The dist/ folder contains compiled code
```

**Frontend:**
```bash
cd apps/frontend

# Build
pnpm run build

# Test production build locally
pnpm run start
```

### 8.3 Environment Setup - Production

**Backend `.env.production`:**
```bash
NODE_ENV=production
PORT=4000
DATABASE_URL="postgresql://user:password@prod-db-host:5432/db"
DATABASE_SSL=true
REDIS_URL="redis://prod-redis-host:6379"
JWT_SECRET="super-long-secure-random-string"
ALLOWED_ORIGINS="https://yourapp.com,https://www.yourapp.com"
SENTRY_DSN="your-production-sentry-dsn"
```

**Frontend `.env.production`:**
```bash
NEXT_PUBLIC_API_URL=https://api.yourapp.com/api
NEXT_PUBLIC_SITE_URL=https://yourapp.com
NEXT_PUBLIC_GA_TRACKING_ID=UA-XXXXXXXXX-X
```

### 8.4 Deployment Options

#### Option 1: VPS (DigitalOcean, Linode, etc.)

**Setup Script:**
```bash
#!/bin/bash
# deploy.sh

# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Install pnpm
npm install -g pnpm

# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Install Redis
sudo apt install -y redis-server

# Install Nginx
sudo apt install -y nginx

# Clone repository
git clone https://github.com/your-org/retail-framework.git
cd retail-framework

# Install dependencies
pnpm install

# Build
cd apps/backend && pnpm run build
cd ../frontend && pnpm run build

# Setup PM2 for process management
npm install -g pm2

# Start backend
cd apps/backend
pm2 start dist/main.js --name retail-backend

# Start frontend
cd apps/frontend
pm2 start npm --name retail-frontend -- start

# Save PM2 config
pm2 save
pm2 startup
```

**Nginx Configuration:**
```nginx
# /etc/nginx/sites-available/yourapp

# Backend API
server {
    listen 80;
    server_name api.yourapp.com;

    location / {
        proxy_pass http://localhost:4000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

# Frontend
server {
    listen 80;
    server_name yourapp.com www.yourapp.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable sites:
```bash
sudo ln -s /etc/nginx/sites-available/yourapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

**SSL with Let's Encrypt:**
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourapp.com -d www.yourapp.com -d api.yourapp.com
```

#### Option 2: Docker Deployment

**Production Dockerfile (Backend):**
```dockerfile
FROM node:20-alpine AS base

# Install dependencies
FROM base AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable pnpm && pnpm install --frozen-lockfile --prod

# Build
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN corepack enable pnpm && pnpm run build

# Production
FROM base AS runner
WORKDIR /app
ENV NODE_ENV production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nestjs

COPY --from=builder --chown=nestjs:nodejs /app/dist ./dist
COPY --from=builder --chown=nestjs:nodejs /app/node_modules ./node_modules
COPY --chown=nestjs:nodejs package.json ./

USER nestjs
EXPOSE 4000

CMD ["node", "dist/main"]
```

**docker-compose.production.yml:**
```yaml
version: '3.8'

services:
  backend:
    build:
      context: ./apps/backend
      dockerfile: Dockerfile.prod
    ports:
      - "4000:4000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  frontend:
    build:
      context: ./apps/frontend
      dockerfile: Dockerfile.prod
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}
    restart: unless-stopped

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    volumes:
      - redis-data:/data
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - backend
      - frontend
    restart: unless-stopped

volumes:
  postgres-data:
  redis-data:
```

Deploy:
```bash
docker-compose -f docker-compose.production.yml up -d
```

#### Option 3: Platform-as-a-Service

**Vercel (Frontend):**
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd apps/frontend
vercel --prod
```

**Railway/Render (Backend):**
- Connect GitHub repository
- Set environment variables
- Deploy automatically on push

### 8.5 Database Migration in Production

```bash
# SSH into production server
ssh user@yourserver.com

# Navigate to backend
cd /path/to/app/apps/backend

# Run migrations
NODE_ENV=production npx prisma migrate deploy

# Verify
NODE_ENV=production npx prisma migrate status
```

### 8.6 Post-Deployment Verification

```bash
# Check health endpoint
curl https://api.yourapp.com/health

# Check frontend
curl https://yourapp.com

# Check logs
pm2 logs retail-backend
pm2 logs retail-frontend

# Monitor
pm2 monit
```

---

## 9. Troubleshooting

### 9.1 Common Issues

#### Issue: Port Already in Use

**Error:**
```
Error: listen EADDRINUSE: address already in use :::4000
```

**Solution:**
```bash
# Find process using port
lsof -i :4000

# Kill process
kill -9 <PID>

# Or use different port
PORT=4001 pnpm run start:dev
```

#### Issue: Database Connection Failed

**Error:**
```
Error: Can't reach database server at localhost:5432
```

**Solutions:**
```bash
# Check if PostgreSQL is running
pg_isready

# Start PostgreSQL
# macOS:
brew services start postgresql

# Linux:
sudo systemctl start postgresql

# Check DATABASE_URL in .env
# Ensure credentials are correct
```

#### Issue: Prisma Client Not Generated

**Error:**
```
Error: @prisma/client did not initialize yet
```

**Solution:**
```bash
cd apps/backend
npx prisma generate
```

#### Issue: Redis Connection Failed

**Error:**
```
Error: Redis connection to localhost:6379 failed
```

**Solutions:**
```bash
# Check if Redis is running
redis-cli ping

# Should return: PONG

# Start Redis
# macOS:
brew services start redis

# Linux:
sudo systemctl start redis
```

#### Issue: Module Not Found

**Error:**
```
Error: Cannot find module '@/components/Button'
```

**Solutions:**
```bash
# Clear cache and reinstall
rm -rf node_modules
pnpm install

# Rebuild
pnpm run build

# Check tsconfig.json paths configuration
```

#### Issue: Next.js Build Errors

**Error:**
```
Type error: Cannot find module or its corresponding type declarations
```

**Solutions:**
```bash
# Clear Next.js cache
rm -rf .next

# Reinstall dependencies
rm -rf node_modules
pnpm install

# Rebuild
pnpm run build
```

### 9.2 Performance Issues

#### Backend Slow Queries

**Diagnosis:**
```bash
# Enable query logging
# In prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
  log      = ["query", "info", "warn"]
}
```

**Solutions:**
- Add database indexes
- Optimize queries (use select, include efficiently)
- Enable caching
- Use pagination

#### Frontend Slow Loading

**Diagnosis:**
```bash
# Analyze bundle
ANALYZE=true pnpm run build
```

**Solutions:**
- Implement code splitting
- Optimize images
- Enable caching
- Use lazy loading
- Minimize JavaScript

### 9.3 Production Issues

#### High Memory Usage

**Diagnosis:**
```bash
# Check memory usage
pm2 monit

# Or
docker stats
```

**Solutions:**
```bash
# Increase Node.js memory
NODE_OPTIONS=--max_old_space_size=4096 node dist/main

# Restart services
pm2 restart all

# Scale horizontally (add more instances)
```

#### SSL Certificate Issues

**Error:**
```
ERR_CERT_AUTHORITY_INVALID
```

**Solutions:**
```bash
# Renew Let's Encrypt certificate
sudo certbot renew

# Restart Nginx
sudo systemctl restart nginx

# Check certificate expiry
sudo certbot certificates
```

### 9.4 Getting Help

**Resources:**
- GitHub Issues: Report bugs and feature requests
- Documentation: Check official docs
- Community: Discord/Slack channels
- Stack Overflow: Search for similar issues

**Debugging Checklist:**
1. Check error logs
2. Verify environment variables
3. Ensure services are running
4. Check network connectivity
5. Review recent changes
6. Search for similar issues
7. Ask for help with detailed info

---

## Appendix: Quick Reference Commands

### Development
```bash
# Start full stack
pnpm run dev          # All apps
cd apps/backend && pnpm run start:dev
cd apps/frontend && pnpm run dev

# Testing
pnpm run test
pnpm run test:e2e

# Linting
pnpm run lint
pnpm run format
```

### Database
```bash
# Migrations
npx prisma migrate dev
npx prisma migrate reset
npx prisma migrate deploy

# Utilities
npx prisma studio
npx prisma generate
npx prisma db seed
```

### Docker
```bash
# Development
docker-compose up -d
docker-compose down
docker-compose logs -f

# Production
docker-compose -f docker-compose.prod.yml up -d
```

### Git
```bash
git checkout -b feature/name
git add .
git commit -m "feat: description"
git push origin feature/name
```

---

**END OF SETUP AND CONFIGURATION GUIDE**

*For questions or issues, please refer to the troubleshooting section or contact the team.*
