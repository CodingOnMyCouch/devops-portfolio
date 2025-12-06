# Makefile for Protocol Parameter Tracker
# Makes common commands easier to run

.PHONY: help setup up down restart logs clean test deploy

# Default target
help:
	@echo "📋 Available commands:"
	@echo ""
	@echo "  make setup       - Initial setup (copy .env, create directories)"
	@echo "  make up          - Start all services"
	@echo "  make down        - Stop all services"
	@echo "  make restart     - Restart all services"
	@echo "  make logs        - View logs (follow)"
	@echo "  make status      - Check service status"
	@echo "  make clean       - Stop and remove everything"
	@echo "  make backup      - Backup databases"
	@echo "  make test        - Run tests"
	@echo ""
	@echo "🗄️  Database commands:"
	@echo "  make db-postgres - Connect to PostgreSQL"
	@echo "  make db-mongo    - Connect to MongoDB"
	@echo "  make db-redis    - Connect to Redis"
	@echo ""
	@echo "🔧 Terraform commands:"
	@echo "  make tf-init     - Initialize Terraform"
	@echo "  make tf-plan     - Run Terraform plan"
	@echo "  make tf-apply    - Apply Terraform changes"
	@echo ""

# Initial setup
setup:
	@echo "🔧 Setting up development environment..."
	@cp -n .env.example .env || true
	@echo "✅ Created .env file (edit it with your RPC URLs)"
	@mkdir -p monitoring/prometheus monitoring/grafana/provisioning
	@echo "✅ Created monitoring directories"
	@echo ""
	@echo "⚠️  Next steps:"
	@echo "   1. Edit .env and add your RPC URLs"
	@echo "   2. Run 'make up' to start services"

# Start services
up:
	@echo "🚀 Starting all services..."
	@docker-compose up -d
	@echo ""
	@echo "✅ Services started!"
	@echo ""
	@echo "📊 Access points:"
	@echo "   Prometheus: http://localhost:9090"
	@echo "   Grafana:    http://localhost:3001 (admin/admin)"
	@echo "   pgAdmin:    http://localhost:5050 (admin@example.com/admin)"
	@echo "   Mongo UI:   http://localhost:8081 (admin/admin)"
	@echo ""
	@echo "View logs: make logs"
	@echo "Check status: make status"

# Stop services
down:
	@echo "🛑 Stopping services..."
	@docker-compose down
	@echo "✅ Services stopped"

# Restart services
restart:
	@echo "🔄 Restarting services..."
	@docker-compose restart
	@echo "✅ Services restarted"

# View logs
logs:
	@docker-compose logs -f

# Check status
status:
	@echo "📊 Service Status:"
	@docker-compose ps

# Clean everything (including volumes)
clean:
	@echo "⚠️  This will delete ALL data!"
	@read -p "Are you sure? [y/N] " -n 1 -r; \
	echo; \
	if [[ $$REPLY =~ ^[Yy]$$ ]]; then \
		docker-compose down -v; \
		echo "✅ All containers and volumes removed"; \
	fi

# Database connections
db-postgres:
	@docker-compose exec postgres psql -U admin -d protocol_tracker

db-mongo:
	@docker-compose exec mongodb mongosh -u admin -p localpass123

db-redis:
	@docker-compose exec redis redis-cli -a localpass123

# Backup databases
backup:
	@echo "💾 Backing up databases..."
	@mkdir -p backups
	@docker-compose exec postgres pg_dump -U admin protocol_tracker > backups/postgres-$$(date +%Y%m%d-%H%M%S).sql
	@echo "✅ PostgreSQL backup created"
	@docker-compose exec mongodb mongodump --username admin --password localpass123 --out /tmp/dump
	@docker cp $$(docker-compose ps -q mongodb):/tmp/dump backups/mongodb-$$(date +%Y%m%d-%H%M%S)
	@echo "✅ MongoDB backup created"
	@echo "Backups saved to ./backups/"

# Run tests
test:
	@echo "🧪 Running tests..."
	@npm run test
	@echo "✅ Tests complete"

# Terraform commands
tf-init:
	@echo "🏗️  Initializing Terraform..."
	@cd terraform/environments/dev && terraform init

tf-plan:
	@echo "📋 Planning Terraform changes..."
	@cd terraform/environments/dev && terraform plan

tf-apply:
	@echo "🚀 Applying Terraform changes..."
	@cd terraform/environments/dev && terraform apply

# Deploy to staging
deploy-staging:
	@echo "🚀 Deploying to staging..."
	@./scripts/deploy.sh staging

# Deploy to production
deploy-production:
	@echo "🚀 Deploying to production..."
	@./scripts/deploy.sh production
	
# Show service URLs
urls:
	@echo "📊 Service URLs:"
	@echo ""
	@echo "Monitoring:"
	@echo "  Prometheus:     http://localhost:9090"
	@echo "  Grafana:        http://localhost:3001"
	@echo ""
	@echo "Database UIs:"
	@echo "  pgAdmin:        http://localhost:5050"
	@echo "  Mongo Express:  http://localhost:8081"
	@echo ""
	@echo "Databases:"
	@echo "  PostgreSQL:     localhost:5432"
	@echo "  MongoDB:        localhost:27017"
	@echo "  Redis:          localhost:6379"

# Quick health check
health:
	@echo "🏥 Health Check:"
	@docker-compose ps | grep "Up"
	@echo ""
	@echo "Testing connections..."
	@docker-compose exec postgres pg_isready -U admin && echo "✅ PostgreSQL: OK" || echo "❌ PostgreSQL: FAIL"
	@docker-compose exec redis redis-cli -a localpass123 ping > /dev/null 2>&1 && echo "✅ Redis: OK" || echo "❌ Redis: FAIL"
	@docker-compose exec mongodb mongosh --quiet --eval "db.adminCommand('ping')" > /dev/null 2>&1 && echo "✅ MongoDB: OK" || echo "❌ MongoDB: FAIL"
