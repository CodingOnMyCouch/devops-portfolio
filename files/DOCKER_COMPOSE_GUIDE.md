# 🐳 Docker Compose Guide

## Quick Start

```bash
# 1. Copy environment file
cp .env.example .env

# 2. Edit .env and add your RPC URLs
nano .env  # or vim, code, etc.

# 3. Start all services
docker-compose up -d

# 4. Check status
docker-compose ps

# 5. View logs
docker-compose logs -f
```

---

## 📦 What's Running

After running `docker-compose up -d`, you'll have these services:

| Service | Port | Description | Access |
|---------|------|-------------|--------|
| **PostgreSQL** | 5432 | Relational database | `localhost:5432` |
| **MongoDB** | 27017 | Time-series data | `localhost:27017` |
| **Redis** | 6379 | Caching layer | `localhost:6379` |
| **Prometheus** | 9090 | Metrics collection | http://localhost:9090 |
| **Grafana** | 3001 | Dashboards | http://localhost:3001 |
| **pgAdmin** | 5050 | PostgreSQL UI | http://localhost:5050 |
| **Mongo Express** | 8081 | MongoDB UI | http://localhost:8081 |

---

## 🚀 Common Commands

### Start Services
```bash
# Start all services in background
docker-compose up -d

# Start specific service
docker-compose up -d postgres

# Start and watch logs
docker-compose up
```

### Stop Services
```bash
# Stop all services
docker-compose stop

# Stop specific service
docker-compose stop postgres

# Stop and remove containers
docker-compose down

# Stop and remove everything (including volumes)
docker-compose down -v
```

### View Logs
```bash
# All services
docker-compose logs

# Follow logs (live)
docker-compose logs -f

# Specific service
docker-compose logs postgres

# Last 100 lines
docker-compose logs --tail=100

# Follow specific service
docker-compose logs -f mongodb
```

### Check Status
```bash
# List running containers
docker-compose ps

# Show resource usage
docker stats

# Inspect a service
docker-compose exec postgres sh
```

### Restart Services
```bash
# Restart all
docker-compose restart

# Restart specific service
docker-compose restart postgres

# Rebuild and restart
docker-compose up -d --build
```

---

## 🔧 Service Details

### PostgreSQL

**Connection String:**
```
postgresql://admin:localpass123@localhost:5432/protocol_tracker
```

**Connect via CLI:**
```bash
docker-compose exec postgres psql -U admin -d protocol_tracker
```

**pgAdmin:**
- URL: http://localhost:5050
- Email: `admin@example.com`
- Password: `admin`
- Add server:
  - Host: `postgres`
  - Port: `5432`
  - Username: `admin`
  - Password: `localpass123`

---

### MongoDB

**Connection String:**
```
mongodb://admin:localpass123@localhost:27017
```

**Connect via CLI:**
```bash
docker-compose exec mongodb mongosh -u admin -p localpass123
```

**Mongo Express:**
- URL: http://localhost:8081
- Username: `admin`
- Password: `admin`

---

### Redis

**Connection String:**
```
redis://:localpass123@localhost:6379
```

**Connect via CLI:**
```bash
docker-compose exec redis redis-cli -a localpass123
```

**Test Connection:**
```bash
docker-compose exec redis redis-cli -a localpass123 ping
# Should return: PONG
```

---

### Prometheus

**Access:**
- URL: http://localhost:9090
- Status: http://localhost:9090/targets
- Metrics: http://localhost:9090/metrics

**Query Examples:**
```promql
# CPU usage
rate(process_cpu_seconds_total[5m])

# Memory usage
process_resident_memory_bytes

# HTTP requests
http_requests_total
```

---

### Grafana

**Access:**
- URL: http://localhost:3001
- Username: `admin`
- Password: `admin`

**First-time Setup:**
1. Login with admin/admin
2. Add Prometheus data source:
   - Type: Prometheus
   - URL: `http://prometheus:9090`
   - Save & Test
3. Import dashboard:
   - Dashboard ID: 1860 (Node Exporter)
   - Select Prometheus data source

---

## 🛠️ Development Workflow

### 1. Initial Setup
```bash
# Clone/navigate to project
cd devops-clean

# Copy environment file
cp .env.example .env

# Add your RPC URLs to .env
vim .env

# Start databases only
docker-compose up -d postgres mongodb redis
```

### 2. Verify Databases
```bash
# Check all services are healthy
docker-compose ps

# Should show "healthy" status for all
```

### 3. Connect Your Application
```bash
# Your app can connect to:
# - PostgreSQL: localhost:5432
# - MongoDB: localhost:27017
# - Redis: localhost:6379
```

### 4. Monitor Services
```bash
# Watch logs
docker-compose logs -f

# Check resource usage
docker stats
```

---

## 🔍 Troubleshooting

### Service Won't Start

```bash
# Check logs
docker-compose logs <service-name>

# Example:
docker-compose logs postgres

# Common issues:
# - Port already in use
# - Volume permission issues
# - Missing environment variables
```

### Port Already in Use

```bash
# Find what's using the port
lsof -i :5432  # PostgreSQL
lsof -i :27017 # MongoDB
lsof -i :6379  # Redis

# Kill the process or change port in docker-compose.yml
```

### Volume Permission Issues

```bash
# Reset volumes
docker-compose down -v

# Start fresh
docker-compose up -d
```

### Can't Connect to Database

```bash
# Check service is running
docker-compose ps

# Check health status
docker-compose ps | grep healthy

# Test connection from within container
docker-compose exec postgres psql -U admin -d protocol_tracker

# Check network
docker network ls
docker network inspect devops-clean_protocol-network
```

### Out of Disk Space

```bash
# Remove unused images
docker image prune -a

# Remove unused volumes
docker volume prune

# Remove everything (careful!)
docker system prune -a --volumes
```

---

## 🧹 Cleanup

### Remove Containers (Keep Data)
```bash
docker-compose down
```

### Remove Everything (Including Data)
```bash
# WARNING: This deletes all data!
docker-compose down -v
```

### Remove Specific Volume
```bash
# List volumes
docker volume ls

# Remove specific volume
docker volume rm devops-clean_postgres_data
```

---

## 📊 Data Persistence

Data is stored in Docker volumes:

```bash
# List volumes
docker volume ls | grep devops-clean

# You should see:
# devops-clean_postgres_data
# devops-clean_mongo_data
# devops-clean_redis_data
# devops-clean_prometheus_data
# devops-clean_grafana_data
```

### Backup Data

**PostgreSQL:**
```bash
docker-compose exec postgres pg_dump -U admin protocol_tracker > backup.sql
```

**MongoDB:**
```bash
docker-compose exec mongodb mongodump --username admin --password localpass123 --out /dump
docker cp $(docker-compose ps -q mongodb):/dump ./mongodb-backup
```

### Restore Data

**PostgreSQL:**
```bash
docker-compose exec -T postgres psql -U admin protocol_tracker < backup.sql
```

**MongoDB:**
```bash
docker cp ./mongodb-backup $(docker-compose ps -q mongodb):/dump
docker-compose exec mongodb mongorestore --username admin --password localpass123 /dump
```

---

## 🔐 Security Notes

**⚠️ These are DEVELOPMENT settings only!**

For production, you should:
- [ ] Use strong passwords
- [ ] Enable SSL/TLS
- [ ] Use secrets management
- [ ] Restrict network access
- [ ] Enable authentication
- [ ] Regular backups
- [ ] Monitoring and alerts

---

## 🎯 Next Steps

### 1. Add Application Services

Uncomment the `api` and `data-fetcher` services in `docker-compose.yml` once you have the code:

```yaml
api:
  build:
    context: ./services/api
  ports:
    - "3000:3000"
  # ... etc
```

### 2. Add More Exporters

For better monitoring, add exporters:

```yaml
postgres-exporter:
  image: prometheuscommunity/postgres-exporter
  environment:
    DATA_SOURCE_NAME: "postgresql://admin:localpass123@postgres:5432/protocol_tracker?sslmode=disable"
  ports:
    - "9187:9187"
```

### 3. Add Nginx Reverse Proxy

```yaml
nginx:
  image: nginx:alpine
  ports:
    - "80:80"
  volumes:
    - ./nginx.conf:/etc/nginx/nginx.conf
  depends_on:
    - api
```

---

## 📚 Additional Resources

- [Docker Compose Docs](https://docs.docker.com/compose/)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [MongoDB Docs](https://docs.mongodb.com/)
- [Redis Docs](https://redis.io/docs/)
- [Prometheus Docs](https://prometheus.io/docs/)
- [Grafana Docs](https://grafana.com/docs/)

---

## ✅ Quick Health Check

```bash
# Run this to verify everything is working:
docker-compose ps

# All services should show "Up" and "healthy"
# If not, check logs:
docker-compose logs
```

---

**Your local development environment is ready!** 🚀

Start with: `docker-compose up -d`

