# Stripe POC - Development Makefile
# Based on Dragon project pattern

.PHONY: help up down restart logs clean install db-reset stripe-webhook

help: ## Show this help message
	@echo "Stripe POC - Available Commands:"
	@echo ""
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-20s\033[0m %s\n", $$1, $$2}'
	@echo ""

# ====================================
# Docker Commands
# ====================================

up: ## Start all services (database, redis, etc.)
	docker compose up -d
	@echo "✓ Services started"
	@echo "  PostgreSQL: localhost:5432"
	@echo "  Redis: localhost:6379"
	@echo "  S3 Ninja: http://localhost:9000"
	@echo "  MailHog UI: http://localhost:8025"

up-full: ## Start all services including backend and web
	docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
	@echo "✓ Full stack started"
	@echo "  Backend: http://localhost:3000"
	@echo "  Web: http://localhost:3001"

down: ## Stop all services
	docker compose down
	docker compose -f docker-compose.dev.yml down 2>/dev/null || true
	@echo "✓ Services stopped"

restart: down up ## Restart all services

logs: ## Show logs from all services
	docker compose logs -f

logs-backend: ## Show backend logs only
	docker compose -f docker-compose.dev.yml logs -f backend

logs-web: ## Show web logs only
	docker compose -f docker-compose.dev.yml logs -f web

logs-db: ## Show database logs only
	docker compose logs -f postgres

clean: ## Remove all containers, volumes, and images
	docker compose -f docker-compose.yml -f docker-compose.dev.yml down -v --remove-orphans
	@echo "✓ Cleaned up all Docker resources"

# ====================================
# Database Commands
# ====================================

db-shell: ## Open PostgreSQL shell
	docker exec -it stripe-poc-postgres psql -U stripe_poc -d stripe_poc

db-reset: ## Reset database (WARNING: destroys all data)
	@echo "⚠️  WARNING: This will delete ALL data in the database!"
	@read -p "Are you sure? [y/N] " -n 1 -r; \
	echo; \
	if [[ $$REPLY =~ ^[Yy]$$ ]]; then \
		docker compose down postgres; \
		docker volume rm stripe-poc_postgres_data 2>/dev/null || true; \
		docker compose up -d postgres; \
		echo "✓ Database reset complete"; \
	else \
		echo "Cancelled"; \
	fi

db-backup: ## Backup database to file
	@mkdir -p ./backups
	docker exec stripe-poc-postgres pg_dump -U stripe_poc stripe_poc > ./backups/backup_$$(date +%Y%m%d_%H%M%S).sql
	@echo "✓ Database backup created in ./backups/"

db-restore: ## Restore database from latest backup
	@latest=$$(ls -t ./backups/*.sql | head -1); \
	if [ -z "$$latest" ]; then \
		echo "❌ No backup files found in ./backups/"; \
		exit 1; \
	fi; \
	echo "Restoring from: $$latest"; \
	cat $$latest | docker exec -i stripe-poc-postgres psql -U stripe_poc stripe_poc; \
	echo "✓ Database restored"

# ====================================
# Development Commands
# ====================================

install: ## Install all dependencies
	pnpm install
	@echo "✓ Dependencies installed"

dev: up ## Start development servers (local, not Docker)
	pnpm dev

dev-backend: up ## Start only backend (local)
	pnpm --filter backend dev

dev-web: ## Start only web frontend (local)
	pnpm --filter web dev

dev-mobile: ## Start mobile app (Expo)
	pnpm --filter mobile dev

build: ## Build all apps
	pnpm build

lint: ## Run linters
	pnpm lint

test: ## Run tests
	pnpm --filter backend test

# ====================================
# Stripe Commands
# ====================================

stripe-webhook: ## Start Stripe CLI webhook forwarding
	docker compose --profile stripe-webhook up stripe-cli

stripe-login: ## Login to Stripe CLI
	docker run -it --rm stripe/stripe-cli:latest login

stripe-events: ## Listen to Stripe events
	docker run -it --rm stripe/stripe-cli:latest events

# ====================================
# Utility Commands
# ====================================

status: ## Show status of all services
	@echo "Docker Services:"
	@docker compose ps
	@echo ""
	@echo "Docker Volumes:"
	@docker volume ls | grep stripe-poc

redis-cli: ## Open Redis CLI
	docker exec -it stripe-poc-redis redis-cli

mailhog: ## Open MailHog UI in browser
	@open http://localhost:8025 2>/dev/null || xdg-open http://localhost:8025 2>/dev/null || echo "MailHog UI: http://localhost:8025"

s3-ui: ## Open S3 Ninja UI in browser
	@open http://localhost:9000 2>/dev/null || xdg-open http://localhost:9000 2>/dev/null || echo "S3 Ninja UI: http://localhost:9000"

health: ## Check health of all services
	@echo "Checking services..."
	@curl -s http://localhost:3000/health > /dev/null && echo "✓ Backend: healthy" || echo "✗ Backend: down"
	@curl -s http://localhost:3001 > /dev/null && echo "✓ Web: healthy" || echo "✗ Web: down"
	@docker exec stripe-poc-postgres pg_isready -U stripe_poc > /dev/null && echo "✓ PostgreSQL: healthy" || echo "✗ PostgreSQL: down"
	@docker exec stripe-poc-redis redis-cli ping > /dev/null && echo "✓ Redis: healthy" || echo "✗ Redis: down"

# ====================================
# Quick Setup
# ====================================

setup: ## First-time setup (install deps, start services, setup env)
	@echo "🚀 Setting up Stripe POC..."
	@if [ ! -f .env ]; then \
		cp .env.example .env; \
		echo "✓ Created .env file - PLEASE EDIT IT WITH YOUR STRIPE KEYS"; \
	else \
		echo "✓ .env file already exists"; \
	fi
	@if [ ! -f apps/backend/.env ]; then \
		cp apps/backend/.env.example apps/backend/.env; \
		echo "✓ Created apps/backend/.env file"; \
	else \
		echo "✓ apps/backend/.env file already exists"; \
	fi
	@echo "📦 Installing dependencies..."
	pnpm install
	@echo "🐳 Starting Docker services..."
	docker compose up -d
	@echo ""
	@echo "✓ Setup complete!"
	@echo ""
	@echo "⚠️  IMPORTANT: Edit .env and add your Stripe API keys before running 'make dev'"
	@echo ""
	@echo "Next steps:"
	@echo "  1. Edit .env: nano .env"
	@echo "  2. Add Stripe keys from: https://dashboard.stripe.com/test/apikeys"
	@echo "  3. Start development: make dev"
	@echo "  4. Visit http://localhost:3001 (web) and http://localhost:3000 (API)"
	@echo ""

rebuild: ## Rebuild Docker images (after Dockerfile changes)
	docker compose -f docker-compose.yml -f docker-compose.dev.yml build --no-cache
	@echo "✓ Docker images rebuilt"

clean-build: ## Clean Docker build cache
	docker builder prune -af
	@echo "✓ Docker build cache cleaned"
