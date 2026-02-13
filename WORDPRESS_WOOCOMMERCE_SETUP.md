# WordPress + WooCommerce Store Setup Guide

This guide provides step-by-step instructions to set up a WordPress + WooCommerce store using the existing Urumi Docker/Kubernetes infrastructure.

## Overview

The Urumi platform provides:
- **One-click provisioning** of WooCommerce stores in 2-3 minutes
- **Complete isolation** with each store in its own Kubernetes namespace
- **Automated WordPress + WooCommerce installation** via custom Docker image
- **Web dashboard** for store management
- **Real-time status monitoring** with automatic polling

## Prerequisites

### Required Tools
- **Node.js 20+** - Download from https://nodejs.org/
- **Docker Desktop** - Download from https://www.docker.com/products/docker-desktop/
- **kubectl CLI** - Install with `choco install kubernetes-cli`
- **Helm 3 CLI** - Install with `choco install kubernetes-helm`
- **k3d CLI** - Install with `choco install k3d`

### Optional but Recommended
- **Chocolatey** package manager for easy installation

## Phase 1: Infrastructure Setup (15-20 minutes)

### Step 1: Install Prerequisites

```powershell
# Install Chocolatey (if not already installed)
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Install required tools
choco install kubernetes-cli kubernetes-helm k3d -y
```

### Step 2: Create Kubernetes Cluster

```powershell
# Create k3d cluster with port mapping for ingress
k3d cluster create urumi-local --port "80:80@loadbalancer"

# Verify cluster is running
kubectl cluster-info
kubectl get nodes
```

Expected output:
```
NAME                       STATUS   ROLES                  AGE   VERSION
k3d-urumi-local-server-0   Ready    control-plane,master   1m    v1.x.x
```

### Step 3: Build Custom WordPress+WooCommerce Image

```powershell
cd docker/wordpress-woocommerce

# Build the Docker image with WooCommerce pre-installed
docker build -t urumi/wordpress-woocommerce:latest .

# Import image into k3d cluster
k3d image import urumi/wordpress-woocommerce:latest -c urumi-local
```

### Step 4: Start Database

```powershell
# Start PostgreSQL for storing store metadata
docker run -d --name urumi-postgres `
  -e POSTGRES_DB=urumi `
  -e POSTGRES_USER=urumi `
  -e POSTGRES_PASSWORD=urumi123 `
  -p 5432:5432 `
  postgres:15

# Verify it's running
docker ps | grep postgres
```

## Phase 2: Application Setup (10 minutes)

### Step 5: Setup Backend API

```powershell
cd backend

# Install dependencies
npm install

# Create environment configuration
cp .env.example .env

# Run database migrations
npm run migrate

# Start backend server
npm run dev
```

**Expected Output:**
```
Server started on port 3000
Configuration: {...}
```

**Backend URL:** http://localhost:3000

### Step 6: Setup Dashboard

```powershell
cd dashboard

# Install dependencies
npm install

# Create environment configuration
cp .env.example .env

# Start dashboard
npm run dev
```

**Expected Output:**
```
  VITE v5.0.8  ready in 500 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

**Dashboard URL:** http://localhost:5173

## Phase 3: Store Creation (2-3 minutes)

### Step 7: Create Your First Store

1. Open http://localhost:5173 in your browser
2. Click "Create Store" button
3. Select "WooCommerce" from the dropdown
4. Click "Create Store"

### Step 8: Monitor Provisioning

- Status will show "Provisioning" with a spinner
- Dashboard polls every 5 seconds for updates
- Wait 2-3 minutes for completion
- Status will change to "Ready" with a green badge

### Step 9: Access Your Store

- Click "Open Store" to view your WooCommerce storefront
- Click "Admin" to access WordPress admin panel
- Store URL: `http://<store-id>.localhost`

## Store Configuration Details

### WordPress Admin Access
- **Username:** `admin`
- **Password:** Randomly generated (you can reset via WordPress)
- **URL:** `http://<store-id>.localhost/wp-admin`

### WooCommerce Setup
The custom Docker image automatically:
- Installs WordPress 6.4
- Installs WooCommerce plugin
- Configures basic WooCommerce settings
- Sets up sample products and categories

### Store Isolation
Each store gets:
- **Dedicated Kubernetes namespace** (e.g., `store-abc123`)
- **Separate WordPress deployment**
- **Isolated MySQL database**
- **Unique subdomain URL**

## DNS Resolution (If Needed)

If `*.localhost` URLs don't resolve automatically:

### Option 1: Use nip.io (Recommended)
Edit `backend/.env`:
```
LOCAL_INGRESS_SUFFIX=.127.0.0.1.nip.io
```
Stores will be at: `http://<store-id>.127.0.0.1.nip.io`

### Option 2: Modify hosts file
Add to `C:\Windows\System32\drivers\etc\hosts`:
```
127.0.0.1 <store-id>.localhost
```

## Verification Steps

### Check Backend Health
```bash
curl http://localhost:3000/api/health
```

Expected response:
```json
{
  "status": "healthy",
  "timestamp": "2024-01-01T12:00:00.000Z",
  "checks": {
    "database": true,
    "kubernetes": true,
    "helm": true
  }
}
```

### Check Kubernetes Resources
```bash
# List all namespaces
kubectl get namespaces | grep store

# List pods in store namespace
kubectl get pods -n store-<store-id>

# Check ingress
kubectl get ingress -n store-<store-id>
```

### Check Database
```bash
# Connect to database
docker exec -it urumi-postgres psql -U urumi -d urumi

# List stores
SELECT id, type, status, url FROM stores;

# Exit
\q
```

## Troubleshooting Common Issues

### Port Conflicts

**Backend Port Conflict:**
Edit `backend/.env`:
```
PORT=3001
```

**Dashboard Port Conflict:**
Edit `dashboard/vite.config.ts`:
```typescript
server: {
  port: 5174,  // Change to available port
  host: true
}
```

Don't forget to update CORS settings accordingly.

### Store Stuck at "Provisioning"

**Check backend logs:**
```bash
cd backend
cat logs/combined.log
```

**Check Kubernetes pods:**
```bash
kubectl get pods -n store-<store-id>
kubectl describe pod <pod-name> -n store-<store-id>
kubectl logs <pod-name> -n store-<store-id>
```

### Cannot Access Store URLs

**Check DNS resolution:**
- Verify your chosen DNS method (nip.io or hosts file)
- Test with `ping <store-id>.localhost`

**Check ingress:**
```bash
kubectl get ingress -n store-<store-id>
kubectl describe ingress <ingress-name> -n store-<store-id>
```

### Image Pull Errors

**Ensure image was imported:**
```bash
k3d image import urumi/wordpress-woocommerce:latest -c urumi-local
```

**List images in k3d:**
```bash
docker exec k3d-urumi-local-server-0 crictl images
```

## Next Steps After Setup

### 1. Configure WooCommerce
- Set up payment methods (Stripe, PayPal, etc.)
- Configure shipping zones and methods
- Set up tax calculations
- Configure email notifications

### 2. Add Products
- Use WordPress admin to add your products
- Set up product categories and tags
- Configure product variations (if needed)
- Add product images and descriptions

### 3. Customize Theme
- Install your preferred WordPress theme
- Customize colors, fonts, and layout
- Add your logo and branding
- Configure menus and navigation

### 4. Set Up SSL (For Production)
- Obtain SSL certificates
- Configure ingress with TLS
- Update URLs to use HTTPS

### 5. Monitor Resources
- Use Kubernetes dashboard to monitor resource usage
- Set up monitoring and alerting
- Monitor store performance and uptime

## Production Deployment

When ready for production, refer to `docs/production-deployment.md` for:
- k3s cluster setup
- SSL certificate configuration
- Load balancing
- Monitoring and logging
- Backup strategies
- Security hardening

## Cleanup

To remove everything:

```bash
# Stop services (Ctrl+C in terminals)

# Stop PostgreSQL
docker stop urumi-postgres
docker rm urumi-postgres

# Delete k3d cluster
k3d cluster delete urumi-local

# Remove Docker image
docker rmi urumi/wordpress-woocommerce:latest
```

## Getting Help

If you encounter issues not covered here:

1. **Check backend logs:** `backend/logs/combined.log`
2. **Check frontend console:** Browser DevTools
3. **Check Kubernetes resources:** `kubectl get all -n store-<store-id>`
4. **Open a GitHub issue** with error details

## Quick Reference Commands

```bash
# Start services
cd backend && npm run dev
cd dashboard && npm run dev

# Check cluster
kubectl cluster-info
kubectl get nodes

# Check stores
kubectl get namespaces | grep store
kubectl get pods --all-namespaces | grep store

# Database operations
docker exec -it urumi-postgres psql -U urumi -d urumi

# Health checks
curl http://localhost:3000/api/health
```

---

**That's it! You're ready to provision and manage WordPress + WooCommerce stores!** 🚀

Your stores will be fully isolated, automatically configured, and ready for production use.