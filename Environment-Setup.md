# 1. Overview

This guide will help you set up the Mazadak platform locally for development.

# 2. Prerequisites

Before starting, ensure you have the following installed:
- **Git** (configured with GitHub authentication)
- **Docker** and **Docker Compose**
- **Node.js** (v18 or higher) and **npm** for the frontend
- **GitHub Personal Access Token** (with `read:packages` scope) for pulling Docker images

# 3. Clone All Repositories

### Step 1: Clone the infrastructure repository:

```bash
git clone https://github.com/Mazaadak/mazadak-infrastructure
cd mazadak-infrastructure
```

### Step 2: Run the clone script:

Run the provided script to clone all other Mazadak repositories:

**Linux/Mac:**
```bash
./clone-all-repos.sh
```

**Windows (PowerShell):**
```powershell
.\clone-all-repos.ps1
```

This will clone all microservices, the frontend, and configuration repositories into the current directory.

**Note:** The script excludes the [.github](https://github.com/Mazaadak/.github) (organization-level configuration) and [mazadak-project-management](https://github.com/Mazaadak/mazadak-project-management) (planning only).

# 4. Configure Environment Variables

## 4.1 Backend Services (Docker Compose)

1. Navigate to the infrastructure directory:
   ```bash
   cd mazadak-infrastructure
   ```

2. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

3. Edit `.env` and add your Stripe secret key:
   ```bash
   STRIPE_SECRET_KEY=your_stripe_secret_key_here
   ```

# 5. Authenticate with GitHub Container Registry

To pull the service Docker images from GitHub Container Registry:

```bash
docker login ghcr.io
```

- **Username:** Your GitHub username
- **Password:** Your GitHub Personal Access Token (PAT) with `read:packages` scope

# 6. Start Backend Services

From the infrastructure directory, start all services using Docker Compose:

```bash
cd mazadak-infrastructure
docker-compose up -d
```

This will start:
- All microservices (Config Server, Eureka, Gateway, User, Product Catalog, Auctions, Orders, Payment, Cart, Inventory, Notifications)
- PostgreSQL databases for each service
- Kafka and Kafka UI
- Temporal workflow engine with UI
- Redis for rate limiting
- Observability stack (Grafana, Prometheus, Loki, Tempo)
- MailDev for email testing

**Wait for services to start:** The first startup may take several minutes as services wait for dependencies (Config Server → Eureka → other services).

## 6.1 Check Service Health

View logs to ensure services are running:
```bash
docker-compose logs -f
```

Or check specific service logs:
```bash
docker-compose logs -f mazadak-gateway
```

## 6.2 Access Key Services

Once running, you can access:
- **API Gateway:** http://localhost:18090
- **Eureka Dashboard:** http://localhost:18050
- **Config Server:** http://localhost:18071
- **Kafka UI:** http://localhost:18098
- **Temporal UI:** http://localhost:8088
- **Grafana:** http://localhost:3000
- **Prometheus:** http://localhost:9090
- **MailDev:** http://localhost:1080

# 7. Start Frontend Application

1. Navigate to the UI directory:
   ```bash
   cd ../mazadak-ui
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to:
   ```
   http://localhost:5173
   ```

The frontend will connect to the API Gateway at `http://localhost:18090`.

# 8. Stopping Services

## 8.1 Stop Backend Services
```bash
cd mazadak-infrastructure
docker-compose down
```

## 8.2 Stop Frontend
Press `Ctrl+C` in the terminal running the frontend dev server.

# 9. Troubleshooting

**Services fail to start:**
- Ensure you're logged into GitHub Container Registry (`docker login ghcr.io`)
- Check that ports are not already in use (especially 18090, 18050, 5173)
- Review logs: `docker-compose logs -f [service-name]`

**Database connection issues:**
- Services may fail if databases aren't ready yet
- Wait a few minutes for all health checks to pass
- Restart failed services: `docker-compose restart [service-name]`

# 10. Next Steps

- Review the [Architecture Overview](https://github.com/Mazaadak/.github/wiki/Architecture---Overview) to understand the system design
- Check the [Contribution Guide](https://github.com/Mazaadak/.github/wiki/Contribution-Guide)
- Check the [Platform - Security Model](https://github.com/Mazaadak/.github/wiki/Platform---Security-Model) for authentication details
- Explore individual service wikis for detailed API documentation