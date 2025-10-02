# Troubleshooting Azure App Service Deployment

## 🚨 Common Issues & Solutions

### 1. Application Not Loading

#### Problem
After deployment, the app shows a blank page or generic Azure error page.

#### Possible Causes & Solutions

**A. Server Not Starting**
```bash
# Check if server.js exists and is compiled correctly
ls -la server.js
node server.js  # Test locally

# Verify package.json start script
"start": "node server.js"
```

**B. Missing Dependencies**
```bash
# Ensure production dependencies are installed
npm ci --only=production

# Check if Express is in dependencies (not devDependencies)
"dependencies": {
  "express": "^4.21.2"
}
```

**C. Port Configuration Issues**
The server should use Azure's dynamic port:
```typescript
const port = process.env.PORT || 8080;
```

### 2. Static Assets Not Loading (404 Errors)

#### Problem
Images, CSS, or JS files return 404 errors or wrong content.

#### Solutions

**A. Check Asset Paths**
Ensure assets use relative paths:
```jsx
// ✅ Correct
<img src="./assets/static/logo.png" />

// ❌ Wrong
<img src="/logo.png" />
```

**B. Verify Build Process**
```bash
npm run build
ls -la build/assets/static/  # Should show your assets
```

**C. Express Static Middleware**
Ensure server.ts has proper static serving:
```typescript
app.use(express.static(path.join(__dirname, 'build')));
```

### 3. TypeScript Compilation Errors

#### Problem
Build fails with TypeScript errors during deployment.

#### Solutions

**A. Server Compilation**
```bash
# Test server compilation locally
npm run build:server
ls -la server.js  # Should exist

# Check for TypeScript errors
tsc server.ts --noEmit
```

**B. React Compilation**
```bash
# Test React build
tsc && vite build
ls -la build/  # Should contain React build files
```

**C. Type Definitions**
Ensure all necessary types are installed:
```bash
npm install --save-dev @types/express @types/node
```

### 4. GitHub Actions Deployment Failures

#### Problem
The deployment pipeline fails in GitHub Actions.

#### Common Fixes

**A. Node.js Version Mismatch**
Ensure consistent Node.js versions:
```yaml
# In .github/workflows/azure-app-service-deploy.yml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'  # Match your local version
```

**B. Build Script Failures**
```bash
# Test build process locally
npm ci
CI=false npm run build  # Same command as in pipeline
```

**C. Missing Secrets**
Verify `AZURE_PUBLISH_PROFILE` secret is set in GitHub repository:
- Go to Settings → Secrets and variables → Actions
- Ensure secret contains complete publish profile XML

### 5. Health Check Failures

#### Problem
`/health` endpoint returns errors or Azure reports unhealthy status.

#### Solutions

**A. Check Health Endpoint**
```bash
# Test locally
curl http://localhost:8080/health
# Should return: {"status":"healthy","timestamp":"..."}
```

**B. Server Route Configuration**
Ensure health route is properly defined:
```typescript
app.get('/health', (req, res) => {
  res.status(200).json({
    status: 'healthy',
    timestamp: new Date().toISOString()
  });
});
```

### 6. MIME Type Issues

#### Problem
JavaScript files not loading due to incorrect MIME types.

#### Solution
The Express server automatically handles MIME types, but verify:
```typescript
// Express handles this automatically, but you can be explicit
app.use(express.static(path.join(__dirname, 'build'), {
  setHeaders: (res, path) => {
    if (path.endsWith('.js')) {
      res.setHeader('Content-Type', 'application/javascript');
    }
  }
}));
```

### 7. Routing Issues (React Router)

#### Problem
Direct URLs (e.g., `/dashboard`) return 404 instead of serving React app.

#### Solution
Ensure SPA fallback is configured:
```typescript
// This should be the LAST route in your Express server
app.get('*', (req, res) => {
  // Don't intercept asset requests
  if (req.path.match(/\.(js|css|png|jpg|jpeg|gif|svg|ico|woff|woff2|ttf|eot|map)$/)) {
    return res.status(404).json({ error: 'Asset not found' });
  }
  res.sendFile(path.join(__dirname, 'build', 'index.html'));
});
```

### 8. Performance Issues

#### Problem
App loads slowly or uses excessive resources.

#### Solutions

**A. Check Caching Headers**
```typescript
app.use(express.static(path.join(__dirname, 'build'), {
  maxAge: '1d',    // Cache static files for 1 day
  etag: true,
  lastModified: true
}));
```

**B. Bundle Size Analysis**
```bash
npm run build
# Check build output size in console
```

**C. Memory Usage**
Monitor Azure App Service metrics for memory usage.

## 🔧 Debugging Commands

### Local Testing
```bash
# Full build and test cycle
npm run build
npm run start

# Test health endpoint
curl http://localhost:8080/health

# Test static assets
curl -I http://localhost:8080/assets/static/dashcoloredlogo.png

# Test SPA routing
curl http://localhost:8080/some-route
```

### Production Debugging
```bash
# Check Azure App Service logs
az webapp log tail --name dashproddev --resource-group your-resource-group

# Test production endpoints
curl https://dashproddev.azurewebsites.net/health
curl -I https://dashproddev.azurewebsites.net/assets/static/dashcoloredlogo.png
```

### Build Verification
```bash
# Verify deployment package
mkdir test-deploy && cd test-deploy
cp -r ../build .
cp ../server.js .
cp ../package.json .
npm ci --only=production
node server.js
```

## 📞 Getting Help

### 1. Check Azure App Service Logs
- Go to Azure Portal → Your App Service → Monitoring → Log stream
- Look for startup errors or runtime issues

### 2. GitHub Actions Logs
- Go to your repository → Actions tab
- Check failed workflow runs for detailed error messages

### 3. Local Environment Verification
```bash
# Ensure local environment matches production
node --version    # Should be 20.x
npm --version     # Should be 10.x+
npm run build     # Should complete without errors
npm run start     # Should start server on port 8080
```

### 4. Common Error Patterns

**"Cannot find module"**: Missing dependency or incorrect import
**"Port already in use"**: Kill existing process or use different port
**"ENOENT: no such file"**: Missing build files or incorrect paths
**"TypeError: app.listen is not a function"**: Check Express import/setup

---

*For additional help, see [DEPLOYMENT.md](DEPLOYMENT.md) for setup instructions.*