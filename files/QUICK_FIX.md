# 🚨 QUICK FIX - Your Docker Compose Errors

Based on your error output, here's how to fix everything in 2 minutes.

---

## YOUR TWO ERRORS

### ❌ Error 1: Prometheus Config File Missing
```
error mounting "/home/ik/CV&Work/paramterTracking/files/monitoring/prometheus/prometheus.yml"
```

### ❌ Error 2: MongoDB Port In Use
```
Error: address already in use (port 27017)
```

---

## ✅ FIXES (Copy-Paste These)

### Fix 1: Create Prometheus Config

```bash
# Run this in your terminal (in the files/ directory)
mkdir -p monitoring/prometheus
cat > monitoring/prometheus/prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
EOF
```

---

### Fix 2: Change MongoDB Port

**Edit `docker-compose.yml`** and find this line:
```yaml
  mongodb:
    # ... other stuff ...
    ports:
      - "27017:27017"  # ← Change this line
```

**Change it to:**
```yaml
  mongodb:
    # ... other stuff ...
    ports:
      - "27018:27017"  # ← Now uses port 27018 on your computer
```

**Why?** You already have MongoDB running on port 27017.

---

## ✅ RESTART DOCKER COMPOSE

```bash
# Stop everything
docker-compose down

# Start fresh
docker-compose up -d

# Check all services are running
docker-compose ps
```

**Expected output:**
```
NAME                            STATUS
protocol-tracker-postgres       Up (healthy)
protocol-tracker-mongodb        Up (healthy)
protocol-tracker-redis          Up (healthy)
protocol-tracker-prometheus     Up
protocol-tracker-grafana        Up
protocol-tracker-pgadmin        Up
protocol-tracker-mongo-express  Up
```

All should show "Up" or "Up (healthy)" ✅

---

## 🔍 VERIFY IT WORKS

### Check Services
```bash
docker-compose ps
```

### View Logs
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs mongodb
docker-compose logs prometheus
```

### Access Web UIs
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001 (admin/admin)
- pgAdmin: http://localhost:5050 (admin@example.com/admin)
- Mongo Express: http://localhost:8081 (admin/admin)

---

## 🎯 CONNECTION STRINGS

After the fixes, use these to connect:

**PostgreSQL:**
```
postgresql://admin:localpass123@localhost:5432/protocol_tracker
```

**MongoDB (NEW PORT!):**
```
mongodb://admin:localpass123@localhost:27018
```

**Redis:**
```
redis://:localpass123@localhost:6379
```

---

## ⚠️ STILL HAVING ISSUES?

### Problem: Port still in use

**Find what's using the port:**
```bash
sudo lsof -i :27017
```

**Stop the service:**
```bash
# If it's MongoDB
sudo systemctl stop mongodb
# or
sudo service mongodb stop
```

### Problem: Permission denied

```bash
# Fix permissions
sudo chown -R $USER:$USER monitoring/
```

### Problem: Other ports in use

**Change more ports in docker-compose.yml:**
```yaml
  postgres:
    ports:
      - "5433:5432"  # PostgreSQL on 5433

  redis:
    ports:
      - "6380:6379"  # Redis on 6380

  prometheus:
    ports:
      - "9091:9090"  # Prometheus on 9091
```

---

## 📋 COMPLETE FIXED docker-compose.yml

If you want to just replace the whole file, here's a working version:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: protocol-tracker-postgres
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: localpass123
      POSTGRES_DB: protocol_tracker
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - protocol-network

  mongodb:
    image: mongo:7
    container_name: protocol-tracker-mongodb
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: localpass123
      MONGO_INITDB_DATABASE: protocol_tracker
    ports:
      - "27018:27017"  # ← CHANGED: Now uses 27018
    volumes:
      - mongo_data:/data/db
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017/test --quiet
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - protocol-network

  redis:
    image: redis:7-alpine
    container_name: protocol-tracker-redis
    command: redis-server --appendonly yes --requirepass localpass123
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - protocol-network

  prometheus:
    image: prom/prometheus:latest
    container_name: protocol-tracker-prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml  # ← Now file exists!
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    networks:
      - protocol-network

  grafana:
    image: grafana/grafana:latest
    container_name: protocol-tracker-grafana
    ports:
      - "3001:3000"
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - protocol-network

  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: protocol-tracker-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: admin
    ports:
      - "5050:80"
    depends_on:
      - postgres
    networks:
      - protocol-network

  mongo-express:
    image: mongo-express:latest
    container_name: protocol-tracker-mongo-express
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: localpass123
      ME_CONFIG_MONGODB_URL: mongodb://admin:localpass123@mongodb:27017/
      ME_CONFIG_BASICAUTH_USERNAME: admin
      ME_CONFIG_BASICAUTH_PASSWORD: admin
    ports:
      - "8081:8081"
    depends_on:
      - mongodb
    networks:
      - protocol-network

volumes:
  postgres_data:
    driver: local
  mongo_data:
    driver: local
  redis_data:
    driver: local
  prometheus_data:
    driver: local
  grafana_data:
    driver: local

networks:
  protocol-network:
    driver: bridge
```

---

## ✅ CHECKLIST

- [ ] Created `monitoring/prometheus/prometheus.yml`
- [ ] Changed MongoDB port to 27018 in docker-compose.yml
- [ ] Ran `docker-compose down`
- [ ] Ran `docker-compose up -d`
- [ ] Ran `docker-compose ps` (all show "Up")
- [ ] Opened http://localhost:9090 (Prometheus works)
- [ ] Opened http://localhost:3001 (Grafana works)

---

## 🎯 SUMMARY

**Two Fixes:**
1. ✅ Create prometheus.yml file
2. ✅ Change MongoDB port to 27018

**Commands:**
```bash
mkdir -p monitoring/prometheus
cat > monitoring/prometheus/prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
EOF

# Then edit docker-compose.yml to change MongoDB port

docker-compose down
docker-compose up -d
docker-compose ps
```

**Done!** 🚀

---

For detailed explanation of what each line does, see:
[DOCKER_EXPLAINED.md](./DOCKER_EXPLAINED.md)

