# EnclaveMD - Quick Start Guide

**For complete documentation, see [SETUP.md](./SETUP.md)**

## 🚀 First Time Setup

```bash
# 1. Run the setup script (creates symlinks, .env files, etc.)
cd enclavemd-infrastructure
./scripts/setup.sh

# 2. Edit the .env file and add your OpenAI API key
cd docker-compose
nano .env  # or use your preferred editor
# Add: OPENAI_API_KEY=sk-your-actual-key-here

# 3. Start all services
docker-compose up -d

# 4. Wait 30-60 seconds, then verify
cd ..
./scripts/verify-setup.sh

# 5. Start frontend (in a new terminal)
cd ../enclavemd-frontend
npm install  # if not already done
npm run dev
```

## 📍 Access Points

- **Frontend**: http://localhost:3000
- **API Gateway**: http://localhost:8080
- **Grafana**: http://localhost:3010 (admin/admin123)
- **MinIO Console**: http://localhost:9001 (enclave/enclave123)
- **RabbitMQ Management**: http://localhost:15672 (enclave/enclave123)
- **Prometheus**: http://localhost:9090

## 🛑 Daily Commands

### Start Everything
```bash
cd enclavemd-infrastructure/docker-compose
docker-compose up -d
cd ../../enclavemd-frontend
npm run dev
```

### Stop Everything
```bash
# Stop frontend: Ctrl+C in terminal

# Stop backend
cd enclavemd-infrastructure/docker-compose
docker-compose down
```

### Check Status
```bash
cd enclavemd-infrastructure
./scripts/verify-setup.sh
```

### View Logs
```bash
cd enclavemd-infrastructure/docker-compose
docker-compose logs -f [service-name]
```

## 🧪 Quick Tests

```bash
cd enclavemd-infrastructure

# Test authentication
./scripts/test-auth.sh

# Upload document
./scripts/test-upload.sh scripts/sample-medical-report.txt

# Test AI query
./scripts/test-query.sh "What medication am I taking?"
```

## 🔧 Troubleshooting

**Services won't start?**
```bash
cd enclavemd-infrastructure/docker-compose
docker-compose logs
```

**Port already in use?**
```bash
lsof -i :8080  # Check what's using port 8080
```

**Need to start fresh?**
```bash
cd enclavemd-infrastructure/docker-compose
docker-compose down -v  # Removes all data
docker-compose up -d
```

## 📚 Full Documentation

See [SETUP.md](./SETUP.md) for complete setup instructions, all available scripts, monitoring, and troubleshooting.
