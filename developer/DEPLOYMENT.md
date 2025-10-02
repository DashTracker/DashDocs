# Azure App Service Deployment

This repository is configured to automatically deploy to Azure App Service when changes are pushed to the `main` branch.

## 🏗️ Architecture Overview

```
GitHub Actions
    ↓ (builds & deploys)
Azure App Service (Node.js 20)
    ↓ (runs)
Express.js Server (server.js)
    ↓ (serves)
React Build Files + Static Assets
```

## 🚀 Setup Instructions

### 1. Azure App Service Configuration

**Create Azure App Service:**
- Runtime: Node.js 20 LTS
- Operating System: Linux or Windows
- App Service Plan: Choose based on requirements

**Configure App Settings:**
- `NODE_VERSION`: `20-lts`
- `WEBSITE_NODE_DEFAULT_VERSION`: `20.11.0`
- `SCM_DO_BUILD_DURING_DEPLOYMENT`: `false` (we build via GitHub Actions)

### 2. GitHub Repository Secrets

Add these secrets to your GitHub repository:

1. Go to **Settings** > **Secrets and variables** > **Actions**
2. Add `AZURE_PUBLISH_PROFILE`:
   - Download the publish profile from Azure Portal
   - Paste the entire XML content as the secret value

### 3. Deployment Process

**Automatic Deployment:**
- Push to `main` branch triggers GitHub Actions
- Build process compiles TypeScript and React
- Deployment package created with production files
- Express server serves static files on Azure

**Build Steps:**
1. Install dependencies with `npm ci`
2. Compile React app with `tsc && vite build`
3. Compile Express server from `server.ts` to `server.js`
4. Create deployment package with necessary files
5. Deploy to Azure App Service

### 4. Build Configuration

**GitHub Actions Workflow** (`.github/workflows/azure-app-service-deploy.yml`):
```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'

- name: Build application
  run: CI=false npm run build

- name: Create deployment package
  run: |
    mkdir -p deploy-package
    cp -r build deploy-package/
    cp server.ts deploy-package/
    cp package*.json deploy-package/
    cp web.config deploy-package/
    cd deploy-package && npm ci --only=production && npm run build:server

- name: Deploy to Azure App Service
  uses: azure/webapps-deploy@v3
  with:
    publish-profile: ${{ secrets.AZURE_PUBLISH_PROFILE }}
    package: ./deploy-package
```

## 🔧 Production Configuration

### Express.js Server (`server.ts`)

The production server includes:
- **Static file serving** with caching headers
- **Health check endpoint** at `/health`
- **Security headers** (X-Frame-Options, etc.)
- **SPA routing fallback** for React Router
- **Asset optimization** with proper MIME types

### Key Features:
```typescript
// Health monitoring
app.get('/health', (req, res) => {
  res.json({ status: 'healthy', timestamp: new Date().toISOString() });
});

// Static file caching
app.use(express.static(path.join(__dirname, 'build'), {
  maxAge: '1d',
  etag: true,
  lastModified: true
}));

// Security headers
app.use((req, res, next) => {
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
  next();
});
```

### Azure Configuration (`web.config`)

IIS configuration for Node.js hosting:
- Routes requests to `server.js`
- Handles static content properly
- Configures Node.js runtime

## 📊 Monitoring & Health Checks

### Health Endpoint
- **URL**: `https://dashproddev.azurewebsites.net/health`
- **Response**: `{"status":"healthy","timestamp":"2025-09-18T14:02:22.448Z"}`
- **Use**: Azure App Service health monitoring

### Application Insights (Optional)
Configure Application Insights for detailed monitoring:
- Performance metrics
- Error tracking
- Request logging
- Custom telemetry

## 🛠️ Local Testing

Test the production setup locally:

```bash
# Build everything
npm run build

# Start production server
npm run start

# Test health endpoint
curl http://localhost:8080/health

# Test static assets
curl -I http://localhost:8080/assets/static/dashcoloredlogo.png
```

## 🔍 Troubleshooting

### Common Issues:

**1. Build Failures:**
- Check Node.js version (must be 20.x)
- Verify TypeScript compilation
- Check Vite build process

**2. Server Won't Start:**
- Verify `server.js` was compiled from `server.ts`
- Check `package.json` start script
- Review Azure App Service logs

**3. Static Assets Not Loading:**
- Verify assets in `public/assets/static/`
- Check build process copies assets correctly
- Confirm Express static middleware configuration

**4. Routing Issues:**
- Ensure SPA fallback is working
- Check Express route configuration
- Verify web.config for IIS

### Debug Commands:
```bash
# Check deployment package
cd deploy-package && ls -la

# Test server compilation
npm run build:server && node server.js

# Verify build output
ls -la build/assets/static/
```

## 🚀 Production URLs

- **Application**: `https://dashproddev.azurewebsites.net`
- **Health Check**: `https://dashproddev.azurewebsites.net/health`
- **Static Assets**: `https://dashproddev.azurewebsites.net/assets/static/[filename]`

---

*For additional troubleshooting, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md)*