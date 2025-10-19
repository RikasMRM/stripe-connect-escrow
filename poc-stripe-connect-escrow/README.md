# Stripe Connect Escrow POC

Complete Docker development environment for building a marketplace with Stripe Connect escrow payments.

## Quick Start

```bash
# 1. First-time setup
make setup

# 2. Add your Stripe keys
nano .env

# 3. Start development
make dev
```

Visit http://localhost:3001 - You're done!

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [What's Included](#whats-included)
3. [Setup Instructions](#setup-instructions)
4. [Development Workflow](#development-workflow)
5. [Available Commands](#available-commands)
6. [Service URLs](#service-urls)
7. [Testing Webhooks](#testing-webhooks)
8. [Database Management](#database-management)
9. [Troubleshooting](#troubleshooting)
10. [Project Structure](#project-structure)

---

## Prerequisites

- **Docker Desktop** installed and running
- **Node.js 22+** installed
- **pnpm** installed (`npm install -g pnpm`)
- **Stripe account** (free test account at [stripe.com](https://stripe.com))

---

## What's Included

### Infrastructure Services

| Service | Port | Purpose |
|---------|------|---------|
| **PostgreSQL 18** | 5432 | Main database for orders, transactions, users |
| **Redis 7** | 6379 | Session management, caching, queue management |
| **S3 Ninja** | 9000 | Local S3-compatible storage for uploads |
| **MailHog** | 8025 (UI), 1025 (SMTP) | Email testing - catches all outgoing emails |
| **Stripe CLI** | - | Forwards Stripe webhooks to your local backend |

### Applications

| App | Port | Tech Stack |
|-----|------|-----------|
| **Backend API** | 3000 | NestJS REST API |
| **Web Frontend** | 3001 | Next.js 15 with Turbopack |
| **Mobile App** | 19000 | React Native with Expo |

### Developer Tools

- **Makefile** - 30+ convenience commands
- **Environment Templates** - Pre-configured `.env.example` files
- **Health Checks** - Automatic service dependency management
- **Database Backups** - Built-in backup/restore commands

---

## Setup Instructions

### Step 1: Initial Setup (First Time Only)

```bash
# Clone the repository (if not already done)
cd poc-stripe-connect-escrow

# Run the setup command
make setup
```

This will:
- Install all dependencies via pnpm
- Start Docker services (PostgreSQL, Redis, etc.)
- Create `.env` files from templates

### Step 2: Configure Stripe Keys

Get your Stripe keys from: https://dashboard.stripe.com/test/apikeys

Edit `.env`:
```bash
nano .env
```

Add your keys:
```env
STRIPE_SECRET_KEY=sk_test_51...
STRIPE_PUBLISHABLE_KEY=pk_test_51...
STRIPE_WEBHOOK_SECRET=whsec_...  # Get this after setting up webhooks
```

### Step 3: Start Development

```bash
make dev
```

This starts:
- Backend API on http://localhost:3000
- Web frontend on http://localhost:3001

All infrastructure services are already running from step 1!

### Step 4: (Optional) Test Webhooks

In a new terminal:
```bash
make stripe-webhook
```

This forwards Stripe webhooks to your local backend.

---

## Development Workflow

### Two Development Modes

#### Mode 1: Hybrid (Recommended)
**Infrastructure in Docker, Apps run locally**

```bash
make up      # Start Docker services
make dev     # Run apps locally (faster hot-reload)
```

**Benefits:**
- Fast hot-reloading
- Easy debugging
- Consistent infrastructure
- Best developer experience

#### Mode 2: Full Docker
**Everything in Docker**

```bash
make up-full  # Start everything in Docker
```

**Benefits:**
- Complete isolation
- Same environment everywhere
- One command setup

### Daily Workflow

```bash
# Morning - Start everything
make up          # Start Docker services
make dev         # Start dev servers

# Throughout the day - Monitor
make logs        # Watch logs
make health      # Check status

# Evening - Stop everything
make down        # Stop Docker services
# Ctrl+C in dev terminal to stop apps
```

### Feature Development

```bash
# 1. Create feature branch
git checkout -b feature/new-feature

# 2. Start development
make dev

# 3. Make changes, auto-reload works

# 4. Run tests
make test

# 5. Lint code
make lint

# 6. Commit changes
git commit -m "feat: add new feature"
```

---

## Available Commands

Run `make help` to see all available commands. Common ones:

### Infrastructure

```bash
make up              # Start Docker services
make up-full         # Start everything including apps
make down            # Stop all services
make restart         # Restart services
make logs            # View all logs
make logs-backend    # View backend logs only
make logs-db         # View database logs
make status          # Show service status
make health          # Check service health
```

### Development

```bash
make dev             # Start all dev servers (local)
make dev-backend     # Only backend
make dev-web         # Only web
make dev-mobile      # Only mobile
make install         # Install dependencies
make build           # Build all apps
make lint            # Run linters
make test            # Run tests
```

### Database

```bash
make db-shell        # Open PostgreSQL shell
make db-reset        # Reset database (WARNING: destroys data)
make db-backup       # Backup database to ./backups/
make db-restore      # Restore from backup
```

### Stripe

```bash
make stripe-webhook  # Start Stripe webhook forwarding
make stripe-login    # Login to Stripe CLI
make stripe-events   # Listen to Stripe events
```

### Utilities

```bash
make redis-cli       # Open Redis CLI
make mailhog         # Open MailHog UI
make s3-ui           # Open S3 Ninja UI
make clean           # Remove all containers/volumes
make rebuild         # Rebuild Docker images
```

---

## Service URLs

After starting services with `make up` and `make dev`:

| Service | URL | Purpose |
|---------|-----|---------|
| Backend API | http://localhost:3000 | NestJS REST API |
| Backend Health | http://localhost:3000/health | Health check endpoint |
| Web Frontend | http://localhost:3001 | Next.js web app |
| PostgreSQL | localhost:5432 | Database connection |
| Redis | localhost:6379 | Cache/sessions |
| MailHog UI | http://localhost:8025 | View test emails |
| S3 Ninja | http://localhost:9000 | View uploaded files |

---

## Testing Webhooks

### Method 1: Stripe CLI (Recommended)

```bash
# Start webhook forwarding
make stripe-webhook

# This forwards webhooks from Stripe to:
# http://localhost:3000/webhooks/stripe
```

The Stripe CLI will output a webhook signing secret. Add it to your `.env`:
```env
STRIPE_WEBHOOK_SECRET=whsec_...
```

### Method 2: ngrok

```bash
# Install ngrok
brew install ngrok

# Forward port 3000
ngrok http 3000

# Copy the https URL and add it to Stripe Dashboard webhooks
# https://dashboard.stripe.com/test/webhooks
```

---

## Database Management

### Accessing the Database

```bash
# Via Docker (recommended)
make db-shell

# Via local psql
psql postgresql://stripe_poc:stripe_poc_password@localhost:5432/stripe_poc
```

### Running Migrations

When using Prisma (recommended for NestJS):

```bash
# Generate Prisma Client after schema changes
pnpm --filter backend prisma generate

# Create a new migration
pnpm --filter backend prisma migrate dev --name migration_name

# Apply migrations to database
pnpm --filter backend prisma migrate deploy

# Reset database and apply all migrations (WARNING: deletes data)
pnpm --filter backend prisma migrate reset

# Open Prisma Studio (GUI for database)
pnpm --filter backend prisma studio
```

### Backup and Restore

```bash
# Create backup
make db-backup
# Saves to: ./backups/stripe_poc_YYYYMMDD_HHMMSS.sql

# Restore from latest backup
make db-restore

# Or restore specific backup
docker exec -i stripe-poc-postgres psql -U stripe_poc stripe_poc < backups/backup_file.sql
```

### Reset Database

```bash
# WARNING: This deletes ALL data!
make db-reset
```

---

## Troubleshooting

### Common Issues & Solutions

#### 1. Port Already in Use

**Error:**
```
Error starting userland proxy: listen tcp4 0.0.0.0:5432: bind: address already in use
```

**Solution:**
```bash
# Find what's using the port
lsof -i :5432   # PostgreSQL
lsof -i :3000   # Backend
lsof -i :3001   # Web

# Kill the process
kill -9 <PID>
```

#### 2. Database Connection Failed

**Symptom:** Backend can't connect to database

**Solution:**
```bash
# Check PostgreSQL is running
docker ps | grep postgres

# Check logs
make logs-db

# Restart PostgreSQL
docker compose restart postgres

# Verify it's running
make db-shell
```

#### 3. Docker Services Won't Start

**Solution:**
```bash
# Clean everything and start fresh
make clean
make up
```

#### 4. Dependencies Out of Sync

**Solution:**
```bash
# Clean install
rm -rf node_modules
rm pnpm-lock.yaml
make install
```

#### 5. Can't Connect to Backend

**Solution:**
```bash
# Check backend is running
curl http://localhost:3000/health

# If not, check logs
make logs-backend

# Restart backend
make restart
```

#### 6. MailHog Not Receiving Emails

**Check backend SMTP config:**
```env
SMTP_HOST=localhost  # or 'mailhog' if backend in Docker
SMTP_PORT=1025
```

If backend is in Docker, use `mailhog` as hostname:
```env
SMTP_HOST=mailhog
```

#### 7. Stripe CLI Not Forwarding Webhooks

**Solution:**
```bash
# Make sure backend is running
curl http://localhost:3000/webhooks/stripe

# Check Stripe CLI logs
docker logs stripe-poc-stripe-cli

# Restart Stripe CLI
make stripe-webhook
```

#### 8. Hot Reload Not Working in Docker

**Problem:** Code changes don't trigger rebuild.

**Recommended Solution:** Don't run apps in Docker for development:
```bash
make up    # Infrastructure only
make dev   # Apps run locally (fast hot-reload)
```

### Debugging Tips

#### Check Service Health

```bash
make health
```

Expected output:
```
✓ Backend: healthy
✓ Web: healthy
✓ PostgreSQL: healthy
✓ Redis: healthy
```

#### View All Running Containers

```bash
docker ps
```

#### Check Container Logs

```bash
# All services
make logs

# Specific service
make logs-backend
make logs-db
docker logs stripe-poc-postgres
docker logs stripe-poc-redis
```

#### Inspect Environment Variables

```bash
# Check .env is loaded
docker exec stripe-poc-backend env | grep STRIPE

# Check backend can see database
docker exec stripe-poc-backend env | grep DATABASE
```

#### Test Database Connection

```bash
# From host machine
psql postgresql://stripe_poc:stripe_poc_password@localhost:5432/stripe_poc

# From Docker
make db-shell
```

#### Test Redis Connection

```bash
# From host machine
redis-cli -h localhost -p 6379 ping

# From Docker
make redis-cli
```

### Clean Slate Procedure

If everything is broken and you want to start fresh:

```bash
# 1. Stop everything
make down
docker compose -f docker-compose.dev.yml down

# 2. Remove all volumes (WARNING: DELETES DATA)
docker volume rm stripe-poc_postgres_data
docker volume rm stripe-poc_redis_data
docker volume rm stripe-poc_s3_data

# 3. Remove all images
docker rmi stripe-poc-backend stripe-poc-web

# 4. Clean Docker system
docker system prune -af --volumes

# 5. Remove local node_modules
rm -rf node_modules
rm -rf apps/*/node_modules

# 6. Start fresh
make setup
make dev
```

### Performance Issues

#### Docker is Slow on Mac

**Solution 1 - Use hybrid mode (recommended):**
```bash
make up    # Infrastructure in Docker
make dev   # Apps locally
```

**Solution 2 - Increase Docker resources:**
- Docker Desktop → Settings → Resources
- Increase CPUs to 4+
- Increase Memory to 8GB+

---

## Project Structure

```
poc-stripe-connect-escrow/
├── docker-compose.yml           # Main infrastructure services
├── docker-compose.dev.yml       # Optional: Full stack in Docker
├── .dockerignore               # Excludes unnecessary files from builds
├── .env.example                # Environment template
├── .env                        # Your environment (not in git)
├── Makefile                    # Convenience commands
├── README.md                   # This file
│
├── apps/
│   ├── backend/
│   │   ├── Dockerfile.dev      # Backend Docker config
│   │   ├── .env.example        # Backend env template
│   │   ├── init.sql            # Database initialization
│   │   └── src/
│   │
│   ├── web/
│   │   ├── Dockerfile.dev      # Web Docker config
│   │   └── src/
│   │
│   └── mobile/
│       └── src/
│
├── packages/
│   └── (shared code)
│
└── backups/                    # Database backups (git ignored)
```

---

## Email Testing with MailHog

All emails sent from the backend are caught by MailHog:

1. Open http://localhost:8025
2. Send a test email from your app
3. View it in MailHog UI

Example backend configuration:
```typescript
// apps/backend/src/mail/mail.config.ts
export const mailConfig = {
  host: process.env.SMTP_HOST || 'localhost',
  port: parseInt(process.env.SMTP_PORT || '1025'),
  secure: false, // No TLS in development
  // No auth needed for MailHog
};
```

---

## File Storage with S3 Ninja

S3 Ninja provides S3-compatible storage locally:

1. Access UI at http://localhost:9000
2. Create a bucket called `stripe-poc-uploads`
3. Use these credentials in your `.env`:

```env
S3_ENDPOINT=http://localhost:9000
S3_BUCKET=stripe-poc-uploads
S3_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
S3_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

---

## Environment Variables

### Root `.env` (Global Configuration)

```env
# Database
DATABASE_URL=postgresql://stripe_poc:stripe_poc_password@localhost:5432/stripe_poc
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=stripe_poc
DATABASE_USER=stripe_poc
DATABASE_PASSWORD=stripe_poc_password

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PLATFORM_FEE_PERCENT=2.5

# SMTP (MailHog)
SMTP_HOST=localhost
SMTP_PORT=1025

# S3 (S3 Ninja)
S3_ENDPOINT=http://localhost:9000
S3_BUCKET=stripe-poc-uploads
S3_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
S3_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

# Application
NODE_ENV=development
NEXT_PUBLIC_API_URL=http://localhost:3000
```

### When Running Apps in Docker

If you use `make up-full` to run apps in Docker, change these values:

```env
DATABASE_HOST=postgres  # Instead of localhost
REDIS_HOST=redis        # Instead of localhost
SMTP_HOST=mailhog       # Instead of localhost
```

---

## Success Checklist

After setup, verify everything works:

- [ ] `make health` shows all services healthy
- [ ] http://localhost:3000/health returns API response
- [ ] http://localhost:3001 loads Next.js app
- [ ] http://localhost:8025 shows MailHog UI
- [ ] http://localhost:9000 shows S3 Ninja UI
- [ ] `make db-shell` connects to PostgreSQL
- [ ] Backend logs show "Nest application successfully started"
- [ ] Web logs show "Ready in X ms"

**All checked?** You're ready to build!

---

## FAQ

**Q: Should I run apps in Docker or locally?**
A: **Locally** for development (faster). Docker for infrastructure only.

**Q: Do I need to run `make up-full`?**
A: No. Use `make up` (infrastructure) + `make dev` (apps locally).

**Q: Can I use Docker for production?**
A: Yes, but use production Dockerfiles (not `.dev` versions).

**Q: How do I add a new service?**
A: Add to `docker-compose.yml`, run `make restart`.

**Q: Where is my data stored?**
A: Docker volumes. List with `docker volume ls`.

**Q: Can I use ngrok instead of Stripe CLI?**
A: Yes! `ngrok http 3000` then add webhook in Stripe Dashboard.

---

## Additional Resources

- **Stripe Connect Docs**: https://stripe.com/docs/connect
- **NestJS Docs**: https://docs.nestjs.com
- **Next.js Docs**: https://nextjs.org/docs
- **Docker Compose Docs**: https://docs.docker.com/compose/
- **Stripe CLI Docs**: https://stripe.com/docs/stripe-cli

---

## Getting Help

### Check Logs
```bash
make logs        # All services
make logs-backend
make logs-db
```

### Check Status
```bash
make status      # Docker containers
make health      # Service health
docker ps        # Running containers
```

### Gather Debug Information
```bash
# System info
docker version
docker compose version
node --version
pnpm --version

# Service status
make status
make health

# Recent logs
make logs | tail -100
```

---

**Last Updated:** 2025-10-17
**Version:** 1.0

**Ready?** Run `make setup` and start building!
