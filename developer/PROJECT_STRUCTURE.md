# Dash Pro Frontend - Project Structure

## 🏗️ Architecture Overview

This project is a React TypeScript frontend for the Dash Pro trading platform, deployed on **Azure App Service** with a Node.js Express server for static file serving.

## 📁 Project Structure

```
DashFrontEnd/
├── .github/workflows/           # CI/CD Pipeline
│   └── azure-app-service-deploy.yml
├── public/                      # Static Assets (Public)
│   └── assets/static/          # Images, icons (copied to build)
├── src/                        # React Application Source
│   ├── components/            # React Components
│   │   ├── charts/           # Chart-related components
│   │   │   └── MiniChart.tsx # SVG sparkline charts (60x20px)
│   │   ├── layout/           # Header, Footer, Navigation
│   │   ├── trading/          # Trading-specific components
│   │   │   ├── TokenTable.tsx        # Main trading table (Axiom Pro style)
│   │   │   ├── GroupsTable.tsx       # Groups overview (Level 1)
│   │   │   ├── GroupDetail.tsx       # Users in group (Level 2)
│   │   │   ├── UserDetail.tsx        # User call history (Level 3)
│   │   │   └── FilterDialog.tsx      # Filter controls
│   │   └── ui/              # Reusable UI components
│   │       ├── Button.tsx   # Multi-variant button component
│   │       └── Badge.tsx    # Status indicator badges
│   ├── constants/            # App constants and mock data
│   ├── context/             # React Context providers
│   ├── hooks/               # Custom React hooks
│   │   └── useTokens.tsx    # Token data management hook
│   ├── pages/               # Page-level components
│   │   └── TradingDashboard.tsx      # Main dashboard with navigation
│   ├── services/            # API and external service calls
│   ├── styles/              # Global styles and Tailwind
│   ├── types/               # TypeScript type definitions
│   │   └── index.ts         # Core interfaces (Token, Group, User, Call)
│   └── utils/               # Utility functions
├── docs/                       # Enhanced Documentation
│   ├── CURRENT_STATE.md      # Complete project status
│   ├── GROUPS_NAVIGATION.md  # 3-level drill-down guide
│   ├── QUICK_REFERENCE.md    # Instant development guide
│   ├── COMPONENT_API.md      # Updated component reference
│   ├── PROJECT_STRUCTURE.md  # This file
│   ├── ARCHITECTURE.md       # System architecture
│   ├── DEPLOYMENT.md         # Azure deployment guide
│   ├── DEVELOPER_ONBOARDING.md # Setup instructions
│   └── TROUBLESHOOTING.md    # Common issues
├── build/                      # Production Build Output (generated)
├── server.ts                  # Express.js Server (TypeScript)
├── server.js                  # Compiled Express.js Server (generated)
├── web.config                 # Azure App Service IIS Configuration
├── vite.config.ts            # Vite Build Configuration
├── tailwind.config.js        # Tailwind CSS Configuration
├── package.json              # Dependencies and Scripts
└── CLAUDE.md                 # Development Guidelines
```

## 🚀 Deployment Architecture

```
GitHub Actions
    ↓ (builds & deploys)
Azure App Service (Node.js 20)
    ↓ (runs)
Express.js Server (server.js)
    ↓ (serves)
React Build Files (build/)
    ↓ (API calls to)
.NET Backend API (Separate Service)
```

## 🔧 Build Process

1. **TypeScript Compilation**: `tsc` compiles React components
2. **Vite Build**: Creates optimized React bundle in `build/`
3. **Asset Copying**: Static assets copied from `public/assets/static/` to `build/assets/static/`
4. **Server Compilation**: `server.ts` compiled to `server.js`
5. **Deployment Package**: Created with build files, server, and dependencies

## 🛠️ Key Technologies

- **Frontend**: React 18 + TypeScript + Vite
- **Styling**: Tailwind CSS + RemixIcon
- **Server**: Express.js 4.x (for static serving only)
- **Deployment**: Azure App Service + GitHub Actions
- **Build Tool**: Vite (fast build and dev server)

## 📋 Scripts

```bash
# Development
npm run dev              # Start Vite dev server (port 3001)
npm run dev:server       # Test production server locally

# Production
npm run build            # Build React app + compile server
npm run start            # Start production server (port 8080)

# Development Tools
npm run lint             # ESLint code checking
npm run preview          # Preview production build
```

## ⚡ Performance Features

- **Static Asset Caching**: 1-day cache for static files
- **Security Headers**: X-Frame-Options, X-Content-Type-Options, etc.
- **Health Check Endpoint**: `/health` for monitoring
- **Optimized Bundle**: Code splitting and tree shaking
- **Generic Asset Pipeline**: Automatically handles any file type in static folder

## 🔒 Security & Best Practices

- **No Business Logic**: Server only handles static file serving
- **Proper MIME Types**: Assets served with correct content types
- **TypeScript Safety**: Full type checking for both client and server
- **Environment Separation**: Development vs production configurations
- **CI/CD Pipeline**: Automated testing and deployment

## 📊 Asset Management

Assets in `public/assets/static/` are automatically:
- Copied to `build/assets/static/` during build
- Served with proper caching headers
- Accessible via `./assets/static/filename.ext` paths
- Future-proof (any file type supported automatically)

## 🚨 Important Notes

- **Server Purpose**: Express server is ONLY for static file serving, not business logic
- **API Communication**: All data fetching done via external backend APIs
- **TypeScript First**: Both client and server code written in TypeScript
- **Azure Optimized**: Configured specifically for Azure App Service deployment
- **No Static Web Apps**: Migrated from Azure Static Web Apps to App Service for better control

---

*Last Updated: September 2025*
*Deployment: Azure App Service with Node.js 20*