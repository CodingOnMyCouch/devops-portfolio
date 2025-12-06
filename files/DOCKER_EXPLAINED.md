# 🐳 Docker Compose - Line-by-Line Explanation

This document explains every line of the `docker-compose.yml` file and how to fix common errors.

---

## 📋 TABLE OF CONTENTS

1. [File Header](#file-header)
2. [PostgreSQL Service](#postgresql-service)
3. [MongoDB Service](#mongodb-service)
4. [Redis Service](#redis-service)
5. [Prometheus Service](#prometheus-service)
6. [Grafana Service](#grafana-service)
7. [Admin Tools](#admin-tools)
8. [Volumes & Networks](#volumes--networks)
9. [Common Errors & Fixes](#common-errors--fixes)

---

## FILE HEADER

```yaml
version: '3.8'
```

**What it does:**
- Specifies Docker Compose file format version
- Version 3.8 supports all modern features
- Must be first line in the file

---

## POSTGRESQL SERVICE

### Service Definition

```yaml
services:
  postgres:
```

**What it does:**
- Starts the `services:` section
- Defines a service named `postgres`
- Service name is used internally by Docker

---

### Image Selection

```yaml
    image: postgres:15-alpine
```

**What it does:**
- Uses PostgreSQL version 15
- `alpine` variant = smaller, faster image (~80MB vs ~300MB)
- Downloads from Docker Hub if not present locally

**Why Alpine?**
- ✅ Smaller size (faster downloads)
- ✅ Fewer security vulnerabilities
- ✅ Same functionality as full version

---

### Container Name

```yaml
    container_name: protocol-tracker-postgres
```

**What it does:**
- Sets a friendly name for the container
- Without this, Docker generates random names like `files_postgres_1`
- Makes it easier to find with `docker ps`

---

### Environment Variables

```yaml
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: localpass123
      POSTGRES_DB: protocol_tracker
```

**What each variable does:**

**`POSTGRES_USER: admin`**
- Creates a PostgreSQL superuser named "admin"
- This user can create databases, tables, etc.
- Default is "postgres" if not specified

**`POSTGRES_PASSWORD: localpass123`**
- Sets password for the admin user
- ⚠️ Change this in production!
- Required for security

**`POSTGRES_DB: protocol_tracker`**
- Creates initial database on startup
- Can create more databases later
- Without this, only "postgres" database exists

---

### Port Mapping

```yaml
    ports:
      - "5432:5432"
```

**What it does:**
- Format: `"HOST:CONTAINER"`
- Maps port 5432 on your computer → port 5432 in container
- Allows you to connect from your computer using `localhost:5432`

**How it works:**
```
Your Computer           Docker Container
localhost:5432    →     Container:5432
```

**⚠️ Error: "Port already in use"**
- Means something else is using port 5432 (likely PostgreSQL already installed)
- Fix: Change to `"5433:5432"` (host port 5433, container still 5432)

---

### Volumes

```yaml
    volumes:
      - postgres_data:/var/lib/postgresql/data
```

**What it does:**
- Format: `"VOLUME_NAME:CONTAINER_PATH"`
- Stores database data permanently
- Data persists even if container is deleted

**Why it's important:**
- ❌ Without volumes: Data lost when container stops
- ✅ With volumes: Data saved permanently

**Where data is stored:**
- Docker manages the volume location
- View with: `docker volume inspect files_postgres_data`

---

### Health Check

```yaml
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin"]
      interval: 10s
      timeout: 5s
      retries: 5
```

**What each line does:**

**`test: ["CMD-SHELL", "pg_isready -U admin"]`**
- Runs `pg_isready` command inside container
- Checks if PostgreSQL is ready to accept connections
- `-U admin` = check as user "admin"

**`interval: 10s`**
- Run health check every 10 seconds

**`timeout: 5s`**
- Wait maximum 5 seconds for response
- If longer, consider it failed

**`retries: 5`**
- Try 5 times before marking as unhealthy
- Total wait time: 5 retries × 10s = 50 seconds max

**Why health checks matter:**
- Other services can wait until PostgreSQL is "healthy"
- Prevents "connection refused" errors
- Uses `depends_on` with `condition: service_healthy`

---

### Network

```yaml
    networks:
      - protocol-network
```

**What it does:**
- Connects container to `protocol-network`
- All services on same network can talk to each other
- Services can use service names as hostnames

**Example:**
```javascript
// Your app can connect using:
const db = new Pool({
  host: 'postgres',  // ← Use service name, not localhost!
  port: 5432,
  user: 'admin',
  password: 'localpass123'
});
```

---

## MONGODB SERVICE

### Basic Setup

```yaml
  mongodb:
    image: mongo:7
    container_name: protocol-tracker-mongodb
```

**What it does:**
- Uses MongoDB version 7
- No "alpine" variant for Mongo (different base image)
- Names container `protocol-tracker-mongodb`

---

### Environment Variables

```yaml
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: localpass123
      MONGO_INITDB_DATABASE: protocol_tracker
```

**`MONGO_INITDB_ROOT_USERNAME: admin`**
- Creates MongoDB root user
- Root user has all permissions
- Required for authentication

**`MONGO_INITDB_ROOT_PASSWORD: localpass123`**
- Password for root user
- ⚠️ Change in production!

**`MONGO_INITDB_DATABASE: protocol_tracker`**
- Creates initial database
- Can create more databases later

---

### Port Mapping

```yaml
    ports:
      - "27017:27017"
```

**Default MongoDB port: 27017**

**⚠️ ERROR YOU SAW:**
```
Error: address already in use
```

**Why?** You have MongoDB already running on your computer!

**Fixes:**

**Option 1: Stop existing MongoDB**
```bash
# Find MongoDB process
ps aux | grep mongo

# Stop it
sudo systemctl stop mongodb
# or
sudo service mongodb stop
```

**Option 2: Change port (Recommended)**
```yaml
    ports:
      - "27018:27017"  # Use 27018 on your computer
```

Then connect with: `mongodb://admin:localpass123@localhost:27018`

---

### Health Check

```yaml
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017/test --quiet
      interval: 10s
      timeout: 5s
      retries: 5
```

**What it does:**
- Runs `ping` command in MongoDB shell
- Checks if MongoDB is responding
- `--quiet` = don't show extra output

---

## REDIS SERVICE

### Basic Setup

```yaml
  redis:
    image: redis:7-alpine
    container_name: protocol-tracker-redis
```

**What it does:**
- Uses Redis version 7 (in-memory cache)
- Alpine variant for smaller size
- Used for caching, sessions, queues

---

### Command Override

```yaml
    command: redis-server --appendonly yes --requirepass localpass123
```

**What each flag does:**

**`redis-server`**
- Starts Redis server

**`--appendonly yes`**
- Enables data persistence to disk
- Without this: data only in RAM (lost on restart)
- With this: data saved to disk

**`--requirepass localpass123`**
- Sets password for Redis
- Clients must authenticate with: `AUTH localpass123`
- Prevents unauthorized access

---

### Port Mapping

```yaml
    ports:
      - "6379:6379"
```

**Default Redis port: 6379**

**⚠️ If you get "port in use" error:**
```yaml
    ports:
      - "6380:6379"  # Use 6380 on your computer
```

---

### Health Check

```yaml
    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
```

**What it does:**
- Runs `redis-cli incr ping` command
- Increments a counter to test Redis is working
- `--raw` = return raw value

---

## PROMETHEUS SERVICE

### Basic Setup

```yaml
  prometheus:
    image: prom/prometheus:latest
    container_name: protocol-tracker-prometheus
    ports:
      - "9090:9090"
```

**What it does:**
- Prometheus = monitoring/metrics system
- Collects metrics from services
- Provides query interface at http://localhost:9090

---

### Volume Mount (⚠️ ERROR HERE!)

```yaml
    volumes:
      - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
```

**What each line does:**

**Line 1: Configuration file**
```yaml
      - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
```

**Format:** `HOST_PATH:CONTAINER_PATH`
- `./monitoring/prometheus/prometheus.yml` = file on your computer
- `:` = maps to
- `/etc/prometheus/prometheus.yml` = location in container

**⚠️ YOUR ERROR:**
```
error mounting "/home/ik/CV&Work/paramterTracking/files/monitoring/prometheus/prometheus.yml"
...
Check if the specified host path exists
```

**Problem:** The file doesn't exist!

**Fix:**
```bash
# Create the directory structure
mkdir -p monitoring/prometheus

# Create the configuration file
cat > monitoring/prometheus/prometheus.yml << 'EOF'
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
EOF
```

**Line 2: Data storage**
```yaml
      - prometheus_data:/prometheus
```
- Named volume for storing metrics data
- `/prometheus` = where Prometheus stores data in container

---

### Command

```yaml
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/usr/share/prometheus/console_libraries'
      - '--web.console.templates=/usr/share/prometheus/consoles'
```

**What each flag does:**

**`--config.file=/etc/prometheus/prometheus.yml`**
- Tells Prometheus where config file is
- This is the file we mounted

**`--storage.tsdb.path=/prometheus`**
- Where to store metrics data
- This is our volume mount

**`--web.console.libraries=...`**
- Path to web UI libraries
- For the dashboard

**`--web.console.templates=...`**
- Path to web UI templates
- For the dashboard

---

## GRAFANA SERVICE

### Basic Setup

```yaml
  grafana:
    image: grafana/grafana:latest
    container_name: protocol-tracker-grafana
    ports:
      - "3001:3000"
```

**Port mapping explained:**
- Grafana runs on port 3000 inside container
- We map it to 3001 on your computer
- Why? Because port 3000 is often used by other apps

**Access:** http://localhost:3001

---

### Environment Variables

```yaml
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_INSTALL_PLUGINS: grafana-clock-panel
```

**`GF_SECURITY_ADMIN_USER: admin`**
- Default username for Grafana
- Login with this

**`GF_SECURITY_ADMIN_PASSWORD: admin`**
- Default password
- ⚠️ Grafana will ask you to change this on first login

**`GF_INSTALL_PLUGINS: grafana-clock-panel`**
- Auto-installs clock panel plugin
- Can add more plugins here separated by commas

---

### Volumes

```yaml
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning
```

**Line 1: Data storage**
- Saves dashboards, users, settings
- Persists across restarts

**Line 2: Provisioning (optional)**
- Auto-configure datasources and dashboards
- Can skip this if you configure manually

---

### Dependency

```yaml
    depends_on:
      - prometheus
```

**What it does:**
- Starts Grafana AFTER Prometheus
- Ensures Prometheus is running first
- Grafana needs Prometheus for data

---

## ADMIN TOOLS

### pgAdmin (PostgreSQL UI)

```yaml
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
```

**What it does:**
- Web interface for PostgreSQL
- Access: http://localhost:5050
- Login: admin@example.com / admin

**Port explanation:**
- pgAdmin runs on port 80 in container
- We map to 5050 on your computer
- Standard HTTP port inside, custom port outside

---

### Mongo Express (MongoDB UI)

```yaml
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
```

**Environment variables explained:**

**`ME_CONFIG_MONGODB_ADMINUSERNAME`**
- MongoDB username to connect with

**`ME_CONFIG_MONGODB_URL`**
- Connection string to MongoDB
- Notice: uses `mongodb` (service name), not `localhost`!

**`ME_CONFIG_BASICAUTH_USERNAME`**
- Username for Mongo Express UI itself
- This is separate from MongoDB credentials

**Why two sets of credentials?**
1. MongoDB credentials = to connect to database
2. BasicAuth credentials = to access the web UI

---

## VOLUMES & NETWORKS

### Volumes Definition

```yaml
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
```

**What it does:**
- Declares named volumes
- `driver: local` = stored on local disk
- Docker manages where they're stored

**View volumes:**
```bash
docker volume ls
docker volume inspect files_postgres_data
```

**Volume locations:**
- Linux: `/var/lib/docker/volumes/`
- Mac: `~/Library/Containers/com.docker.docker/Data/vms/0/`
- Windows: `C:\ProgramData\Docker\volumes\`

---

### Networks Definition

```yaml
networks:
  protocol-network:
    driver: bridge
```

**What it does:**
- Creates isolated network for services
- `driver: bridge` = standard Docker network

**How services communicate:**
```javascript
// Service-to-service uses service names:
mongodb://admin:pass@mongodb:27017  // ✅ Works
mongodb://admin:pass@localhost:27017 // ❌ Doesn't work

// From your computer uses localhost:
mongodb://admin:pass@localhost:27017 // ✅ Works
```

---

## COMMON ERRORS & FIXES

### ⚠️ Error 1: Port Already in Use

**Error:**
```
Error: address already in use
```

**Why:** Port is used by another program

**Find what's using it:**
```bash
# Linux/Mac
sudo lsof -i :27017
sudo lsof -i :5432

# Or use netstat
netstat -tuln | grep 27017
```

**Fix Option 1: Stop existing service**
```bash
sudo systemctl stop mongodb
sudo systemctl stop postgresql
```

**Fix Option 2: Change port in docker-compose.yml**
```yaml
    ports:
      - "27018:27017"  # Use different host port
      - "5433:5432"    # Use different host port
```

---

### ⚠️ Error 2: prometheus.yml Not Found

**Error:**
```
error mounting "/path/to/prometheus.yml"
```

**Why:** File or directory doesn't exist

**Fix:**
```bash
# Create directory
mkdir -p monitoring/prometheus

# Create file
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

**Or:** Comment out the Prometheus service until you need it:
```yaml
  # prometheus:
  #   image: prom/prometheus:latest
  #   ...
```

---

### ⚠️ Error 3: Permission Denied

**Error:**
```
Permission denied while trying to connect
```

**Fix:**
```bash
# Fix volume permissions
sudo chown -R $USER:$USER monitoring/

# Or run with sudo (not recommended)
sudo docker-compose up -d
```

---

### ⚠️ Error 4: Cannot Connect to Database

**From your application:**

**Wrong:**
```javascript
host: 'localhost'  // ❌ Only works from your computer
```

**Correct:**
```javascript
host: 'postgres'   // ✅ Use service name
host: 'mongodb'    // ✅ Use service name
```

**From your computer:**
```javascript
host: 'localhost'  // ✅ Works from host machine
```

---

## QUICK FIX FOR YOUR ERRORS

Based on your error output, here's what to fix:

### Fix 1: Create prometheus.yml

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
```

### Fix 2: Change MongoDB Port

Edit `docker-compose.yml`:
```yaml
  mongodb:
    # ... other config ...
    ports:
      - "27018:27017"  # Changed from 27017:27017
```

### Fix 3: Restart

```bash
# Stop everything
docker-compose down

# Start again
docker-compose up -d

# Check status
docker-compose ps
```

---

## TESTING CONNECTIONS

### PostgreSQL
```bash
# From your computer
docker-compose exec postgres psql -U admin -d protocol_tracker

# Or with client
psql -h localhost -p 5432 -U admin -d protocol_tracker
```

### MongoDB
```bash
# From your computer
docker-compose exec mongodb mongosh -u admin -p localpass123

# Or with client
mongosh mongodb://admin:localpass123@localhost:27017
```

### Redis
```bash
# From your computer
docker-compose exec redis redis-cli -a localpass123

# Test
redis-cli -h localhost -p 6379 -a localpass123 ping
```

---

## USEFUL COMMANDS

```bash
# View logs
docker-compose logs -f

# View specific service logs
docker-compose logs postgres

# Restart service
docker-compose restart postgres

# Stop all
docker-compose down

# Stop and remove volumes (deletes data!)
docker-compose down -v

# Check status
docker-compose ps

# Execute command in container
docker-compose exec postgres sh
```

---

## SUMMARY

**Key Concepts:**

1. **Services** = Containers that run your apps/databases
2. **Images** = Templates for containers
3. **Volumes** = Persistent storage for data
4. **Networks** = How containers communicate
5. **Ports** = Map container ports to your computer
6. **Environment Variables** = Configuration for services
7. **Health Checks** = Verify service is ready
8. **Depends On** = Control startup order

**Your Errors:**
- ✅ Port 27017 in use → Change to 27018
- ✅ prometheus.yml missing → Create the file
- ✅ Follow fixes above

**After Fixes:**
```bash
docker-compose down
docker-compose up -d
docker-compose ps  # All should be "Up"
```

---

Now you understand every line! 🎉
