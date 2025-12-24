# EnclaveMD - Complete Setup Guide

This guide covers everything you need to run the EnclaveMD system, including all Docker services, frontend, scripts, and configuration.

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [System Architecture](#system-architecture)
3. [Quick Start](#quick-start)
4. [Detailed Setup](#detailed-setup)
5. [Docker Services](#docker-services)
6. [Frontend Setup](#frontend-setup)
7. [Environment Variables](#environment-variables)
8. [Available Scripts](#available-scripts)
9. [Testing](#testing)
10. [Monitoring & Logging](#monitoring--logging)
11. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Software

- **Docker** (version 20.10+)
- **Docker Compose** (version 2.0+)
- **Node.js** (version 18+) - for frontend development
- **npm** or **yarn** - for frontend dependencies
- **curl** - for testing (usually pre-installed)
- **jq** - for JSON parsing in scripts (optional but recommended)

### Verify Installation

```bash
docker --version
docker-compose --version
node --version
npm --version
```

### Required API Keys

- **OpenAI API Key** - Required for the Agent Service (AI queries)
  - Get one at: https://platform.openai.com/api-keys
  - Format: `sk-...`

---

## System Architecture

The EnclaveMD system consists of:

### Backend Services (Docker)
- **Auth Service** (Port 3001) - User authentication and management
- **Document Service** (Port 3002) - Document upload and management
- **Redaction Service** (Port 3005) - PII detection and redaction
- **Agent Service** (Port 3006) - AI agent and RAG processing
- **GraphQL Gateway** (Port 3004) - GraphQL API gateway
- **API Gateway** (Port 8080) - NGINX reverse proxy

### Infrastructure Services (Docker)
- **PostgreSQL** (Port 5432) - Main database
- **RabbitMQ** (Port 5672, Management: 15672) - Message queue
- **MinIO** (Port 9000, Console: 9001) - Object storage (S3-compatible)
- **Fluentd** (Port 24224) - Log aggregation
- **Prometheus** (Port 9090) - Metrics collection
- **Grafana** (Port 3010) - Metrics visualization
- **Node Exporter** (Port 9100) - System metrics

### Frontend
- **React Frontend** (Port 3000) - Web application

---

## Quick Start

### 1. Clone and Navigate

```bash
cd /Users/snojj25/Documents/Faks/RSO/enclavemd-org
```

### 2. Set Up Environment Variables

```bash
cd enclavemd-infrastructure/docker-compose

# Create .env file if it doesn't exist
if [ ! -f .env ]; then
    echo "OPENAI_API_KEY=sk-your-key-here" > .env
    echo "⚠️  Please edit .env and add your OPENAI_API_KEY"
fi
```

### 3. Start All Services

```bash
# Option 1: Using the start script
./scripts/start.sh

# Option 2: Using docker-compose directly
docker-compose up -d

# Option 3: Using Make (from infrastructure root)
cd ../..
make start
```

### 4. Verify Setup

```bash
cd enclavemd-infrastructure
./scripts/verify-setup.sh
```

### 5. Start Frontend (Development)

```bash
cd ../enclavemd-frontend
npm install
npm run dev
```

The frontend will be available at: **http://localhost:3000**

---

## Detailed Setup

### Step 1: Environment Configuration

Create a `.env` file in `enclavemd-infrastructure/docker-compose/`:

```bash
cd enclavemd-infrastructure/docker-compose
cat > .env << EOF
OPENAI_API_KEY=sk-your-actual-openai-api-key-here
EOF
```

**Important:** Replace `sk-your-actual-openai-api-key-here` with your actual OpenAI API key.

### Step 2: Prepare Service Directories

The docker-compose.yml references services from `./services/` directory. You need to create symlinks or copy the services:

```bash
cd enclavemd-infrastructure/docker-compose

# Create services directory
mkdir -p services

# Create symlinks to actual service directories
ln -s ../../enclavemd-auth-service services/auth-service
ln -s ../../enclavemd-document-service services/document-service
ln -s ../../enclavemd-redaction-service services/redaction-service
ln -s ../../enclavemd-agent-service services/agent-service
ln -s ../../enclavemd-graphql-gateway services/graphql-gateway
ln -s ../../enclavemd-api-gateway services/api-gateway
```

### Step 3: Start Infrastructure Services

```bash
cd enclavemd-infrastructure/docker-compose
docker-compose up -d
```

This will start:
- PostgreSQL database
- RabbitMQ message queue
- MinIO object storage
- Fluentd logging
- Prometheus monitoring
- Grafana dashboards
- Node Exporter

### Step 4: Wait for Services to Be Ready

```bash
# Wait for health checks (about 30-60 seconds)
sleep 30

# Check service status
docker-compose ps
```

### Step 5: Initialize MinIO Bucket

```bash
cd enclavemd-infrastructure
./scripts/setup-minio-cors.sh
```

### Step 6: Start Frontend

**Option A: Development Mode (Recommended for development)**

```bash
cd ../enclavemd-frontend
npm install
npm run dev
```

**Option B: Production Mode (Docker)**

```bash
cd enclavemd-frontend
docker build -t enclavemd-frontend .
docker run -p 3000:80 \
  -e VITE_API_URL=http://localhost:8080 \
  -e VITE_GRAPHQL_URL=http://localhost:8080/graphql \
  enclavemd-frontend
```

---

## Docker Services

### Service Ports

| Service | Port | Description |
|---------|------|-------------|
| API Gateway | 8080 | Main entry point for all API requests |
| Auth Service | 3001 | Authentication service |
| Document Service | 3002 | Document management service |
| GraphQL Gateway | 3004 | GraphQL API endpoint |
| Redaction Service | 3005 | PII redaction service |
| Agent Service | 3006 | AI agent service |
| PostgreSQL | 5432 | Database |
| RabbitMQ | 5672 | Message queue |
| RabbitMQ Management | 15672 | RabbitMQ web UI |
| MinIO API | 9000 | Object storage API |
| MinIO Console | 9001 | MinIO web UI |
| Prometheus | 9090 | Metrics collection |
| Grafana | 3010 | Metrics visualization |
| Node Exporter | 9100 | System metrics |

### Service Credentials

**PostgreSQL:**
- User: `enclave`
- Password: `enclave123`
- Database: `enclavemd`

**RabbitMQ:**
- User: `enclave`
- Password: `enclave123`
- Management UI: http://localhost:15672

**MinIO:**
- Access Key: `enclave`
- Secret Key: `enclave123`
- Console: http://localhost:9001

**Grafana:**
- User: `admin`
- Password: `admin123`
- URL: http://localhost:3010

### Managing Services

```bash
cd enclavemd-infrastructure/docker-compose

# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# Stop and remove all data
docker-compose down -v

# View logs
docker-compose logs -f

# View logs for specific service
docker-compose logs -f auth-service

# Restart a specific service
docker-compose restart auth-service

# Rebuild a specific service
docker-compose build auth-service
docker-compose up -d auth-service
```

---

## Frontend Setup

### Development Setup

```bash
cd enclavemd-frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will run on **http://localhost:3000**

### Environment Variables for Frontend

Create a `.env` file in `enclavemd-frontend/`:

```bash
VITE_API_URL=http://localhost:8080
VITE_GRAPHQL_URL=http://localhost:8080/graphql
```

### Building for Production

```bash
cd enclavemd-frontend

# Build
npm run build

# Preview production build
npm run preview
```

### Frontend Docker Build

```bash
cd enclavemd-frontend
docker build -t enclavemd-frontend .
docker run -p 3000:80 \
  -e VITE_API_URL=http://localhost:8080 \
  -e VITE_GRAPHQL_URL=http://localhost:8080/graphql \
  enclavemd-frontend
```

---

## Environment Variables

### Required for Docker Compose

**File:** `enclavemd-infrastructure/docker-compose/.env`

```bash
OPENAI_API_KEY=sk-your-key-here
```

### Service-Specific Environment Variables

These are set in `docker-compose.yml` but can be overridden:

- `DATABASE_URL` - PostgreSQL connection string
- `JWT_SECRET` - JWT token secret (default: `super-secret-jwt-key-change-in-production`)
- `MINIO_ACCESS_KEY` - MinIO access key (default: `enclave`)
- `MINIO_SECRET_KEY` - MinIO secret key (default: `enclave123`)
- `RABBITMQ_URL` - RabbitMQ connection URL
- `TEE_ENCRYPTION_KEY` - TEE encryption key (default: `this-is-a-32-byte-key-for-demo`)

---

## Available Scripts

All scripts are located in `enclavemd-infrastructure/scripts/`

### Setup & Control Scripts

| Script | Description |
|--------|-------------|
| `start.sh` | Start all Docker services |
| `stop.sh` | Stop all Docker services |
| `verify-setup.sh` | Verify system setup and health |
| `setup-minio-cors.sh` | Configure MinIO CORS for frontend access |
| `setup-frontend-access.sh` | Setup frontend access (Kubernetes) |
| `setup-monitoring.sh` | Setup monitoring services |
| `setup-logging.sh` | Setup logging configuration |

### Testing Scripts

| Script | Description |
|--------|-------------|
| `test-auth.sh` | Test authentication endpoints |
| `test-upload.sh <file>` | Upload a document for testing |
| `test-query.sh <query>` | Test AI query functionality |
| `test-pii.sh` | Test PII detection |
| `test-graphql.sh` | Test GraphQL endpoints |
| `test-download.sh` | Test document download |
| `test-direct-upload.sh` | Test direct upload to MinIO |

### Monitoring Scripts

| Script | Description |
|--------|-------------|
| `view-logs.sh` | View logs from all services |
| `monitor-logs.sh` | Monitor logs in real-time |
| `monitor-logs-docker.sh` | Monitor Docker logs |
| `analyze-logs.sh` | Analyze log files |
| `enable-debug-mode.sh` | Enable debug logging |
| `debug-login.sh` | Debug authentication issues |

### Usage Examples

```bash
cd enclavemd-infrastructure

# Start system
./scripts/start.sh

# Verify setup
./scripts/verify-setup.sh

# Test authentication
./scripts/test-auth.sh

# Upload a document
./scripts/test-upload.sh scripts/sample-medical-report.txt

# Test AI query
./scripts/test-query.sh "What medication am I taking?"

# View logs
./scripts/view-logs.sh

# Stop system
./scripts/stop.sh
```

---

## Testing

### 1. Test Authentication

```bash
cd enclavemd-infrastructure
./scripts/test-auth.sh
```

This will:
- Register a test user
- Login and get a JWT token
- Verify the token

### 2. Test Document Upload

```bash
cd enclavemd-infrastructure
./scripts/test-upload.sh scripts/sample-medical-report.txt
```

### 3. Test PII Detection

```bash
cd enclavemd-infrastructure
./scripts/test-pii.sh
```

### 4. Test AI Query

```bash
cd enclavemd-infrastructure
./scripts/test-query.sh "What medication am I taking?"
```

### 5. Test GraphQL

```bash
cd enclavemd-infrastructure
./scripts/test-graphql.sh
```

### Manual Testing with curl

```bash
# Health check
curl http://localhost:8080/health

# Register user
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123","fullName":"Test User"}'

# Login
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}'
```

---

## Monitoring & Logging

### Access Monitoring Dashboards

- **Grafana**: http://localhost:3010 (admin/admin123)
- **Prometheus**: http://localhost:9090
- **RabbitMQ Management**: http://localhost:15672 (enclave/enclave123)
- **MinIO Console**: http://localhost:9001 (enclave/enclave123)

### View Logs

```bash
cd enclavemd-infrastructure/docker-compose

# All services
docker-compose logs -f

# Specific service
docker-compose logs -f auth-service
docker-compose logs -f document-service
docker-compose logs -f redaction-service
docker-compose logs -f agent-service

# Last 100 lines
docker-compose logs --tail=100

# Using scripts
cd ..
./scripts/view-logs.sh
./scripts/monitor-logs.sh
```

### Check Service Health

```bash
cd enclavemd-infrastructure
./scripts/verify-setup.sh

# Or manually
curl http://localhost:3001/health  # Auth
curl http://localhost:3002/health  # Document
curl http://localhost:3005/health  # Redaction
curl http://localhost:3006/health  # Agent
curl http://localhost:8080/health  # API Gateway
```

---

## Troubleshooting

### Services Not Starting

1. **Check Docker is running:**
   ```bash
   docker ps
   ```

2. **Check for port conflicts:**
   ```bash
   # Check if ports are in use
   lsof -i :8080
   lsof -i :3001
   lsof -i :5432
   ```

3. **View service logs:**
   ```bash
   cd enclavemd-infrastructure/docker-compose
   docker-compose logs [service-name]
   ```

4. **Rebuild services:**
   ```bash
   docker-compose build --no-cache
   docker-compose up -d
   ```

### Database Connection Issues

```bash
# Check PostgreSQL is running
docker exec enclave-postgres pg_isready -U enclave

# Connect to database
docker exec -it enclave-postgres psql -U enclave -d enclavemd

# Check tables
docker exec enclave-postgres psql -U enclave -d enclavemd -c "\dt"
```

### MinIO Access Issues

```bash
# Check MinIO is accessible
curl http://localhost:9000/minio/health/live

# Access MinIO console
open http://localhost:9001
# Login: enclave/enclave123
```

### Frontend Not Connecting to Backend

1. **Check API Gateway is running:**
   ```bash
   curl http://localhost:8080/health
   ```

2. **Verify frontend environment variables:**
   ```bash
   cd enclavemd-frontend
   cat .env
   # Should have:
   # VITE_API_URL=http://localhost:8080
   # VITE_GRAPHQL_URL=http://localhost:8080/graphql
   ```

3. **Check CORS settings** (if accessing from different origin)

### OpenAI API Key Issues

1. **Verify .env file exists:**
   ```bash
   cd enclavemd-infrastructure/docker-compose
   cat .env
   ```

2. **Check agent service logs:**
   ```bash
   docker-compose logs agent-service | grep -i "openai\|api"
   ```

3. **Test API key:**
   ```bash
   curl https://api.openai.com/v1/models \
     -H "Authorization: Bearer sk-your-key-here"
   ```

### Clean Start (Remove All Data)

```bash
cd enclavemd-infrastructure/docker-compose

# Stop and remove everything including volumes
docker-compose down -v

# Remove all images (optional)
docker-compose down --rmi all

# Start fresh
docker-compose up -d
```

---

## Quick Reference

### Start Everything

```bash
# 1. Start backend services
cd enclavemd-infrastructure/docker-compose
docker-compose up -d

# 2. Wait for services (30-60 seconds)
sleep 30

# 3. Verify
cd ..
./scripts/verify-setup.sh

# 4. Start frontend
cd ../enclavemd-frontend
npm run dev
```

### Stop Everything

```bash
# Stop frontend (Ctrl+C in terminal)

# Stop backend
cd enclavemd-infrastructure/docker-compose
docker-compose down
```

### Daily Workflow

```bash
# Morning: Start system
cd enclavemd-infrastructure/docker-compose
docker-compose up -d
cd ../../enclavemd-frontend
npm run dev

# Evening: Stop system
cd ../enclavemd-infrastructure/docker-compose
docker-compose down
```

### Check System Status

```bash
cd enclavemd-infrastructure
./scripts/verify-setup.sh
```

---

## Additional Resources

- **API Documentation**: Check individual service READMEs in each service directory
- **Database Schema**: `enclavemd-infrastructure/database/init.sql`
- **Docker Compose Config**: `enclavemd-infrastructure/docker-compose/docker-compose.yml`
- **Makefile Commands**: `enclavemd-infrastructure/Makefile`

---

## Support

If you encounter issues:

1. Run `./scripts/verify-setup.sh` to diagnose
2. Check service logs: `docker-compose logs [service]`
3. Verify all prerequisites are installed
4. Ensure ports are not in use by other applications
5. Check that `.env` file has correct OpenAI API key

---

**Last Updated**: Generated automatically - update as needed
