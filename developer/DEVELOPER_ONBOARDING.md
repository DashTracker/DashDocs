# 🚀 Developer Onboarding Guide

Welcome to the Dash Pro Frontend project! This guide will help you get up and running quickly, whether you're using Zed or VSCode.

## 📋 Prerequisites

### System Requirements
- **Node.js**: 20.x LTS (required for both development and production)
- **npm**: 10.x+ (comes with Node.js)
- **Git**: Latest version for repository management
- **Operating System**: macOS, Linux, or Windows

### Check Your Current Versions
```bash
node --version    # Should be 20.x
npm --version     # Should be 10.x+
git --version     # Any recent version
```

### Install Node.js (if needed)
- **macOS**: `brew install node@20` or download from [nodejs.org](https://nodejs.org)
- **Windows**: Download from [nodejs.org](https://nodejs.org) or use `winget install OpenJS.NodeJS`
- **Linux**: Use your package manager or [NodeSource repository](https://github.com/nodesource/distributions)

## 🏗️ Project Setup

### 1. Clone Repository
```bash
# Clone the repository
git clone [REPOSITORY_URL]
cd DashFrontEnd

# Verify you're in the right directory
ls -la  # Should see package.json, src/, docs/, etc.
```

### 2. Install Dependencies
```bash
# Install all project dependencies
npm install

# Verify installation
npm list --depth=0  # Should show all dependencies
```

### 3. Environment Setup
```bash
# Copy environment template (if exists)
cp .env.example .env  # Only if .env.example exists

# No environment variables required for basic development
# All configuration is handled in the codebase
```

## 🛠️ IDE Setup

## ![Zed](https://github.com/zed-industries/zed/raw/main/assets/logo-96.png) Zed Editor Setup

### Installation
```bash
# macOS (Homebrew)
brew install --cask zed

# Or download from https://zed.dev
```

### Recommended Zed Extensions
1. **TypeScript** (built-in) - TypeScript language support
2. **React** - JSX syntax highlighting and React snippets
3. **TailwindCSS** - Utility-first CSS framework support
4. **ESLint** - JavaScript/TypeScript linting
5. **Prettier** - Code formatting

### Zed Configuration
Create or update `~/.config/zed/settings.json`:
```json
{
  "theme": "Ayu Dark",
  "font_family": "JetBrains Mono",
  "font_size": 14,
  "tab_size": 2,
  "formatter": "prettier",
  "format_on_save": true,
  "lsp": {
    "typescript": {
      "settings": {
        "preferences": {
          "includeCompletionsForModuleExports": true
        }
      }
    }
  },
  "languages": {
    "TypeScript": {
      "format_on_save": true,
      "formatter": "prettier"
    },
    "JavaScript": {
      "format_on_save": true,
      "formatter": "prettier"
    }
  }
}
```

### Zed Keybindings
Create or update `~/.config/zed/keymap.json`:
```json
[
  {
    "context": "Editor",
    "bindings": {
      "cmd-shift-p": "command_palette::Toggle",
      "cmd-p": "file_finder::Toggle",
      "cmd-shift-f": "search::ToggleReplace"
    }
  }
]
```

---

## ![VSCode](https://code.visualstudio.com/favicon.ico) VSCode Setup

### Installation
- Download from [code.visualstudio.com](https://code.visualstudio.com)
- Or use package managers: `brew install --cask visual-studio-code`

### Essential Extensions
Install these extensions for optimal development experience:

```bash
# Install via command line (optional)
code --install-extension ms-vscode.vscode-typescript-next
code --install-extension esbenp.prettier-vscode
code --install-extension dbaeumer.vscode-eslint
code --install-extension bradlc.vscode-tailwindcss
code --install-extension ms-vscode.vscode-json
```

### Recommended Extensions List
1. **TypeScript Importer** - Auto import TypeScript modules
2. **ES7+ React/Redux/React-Native snippets** - React code snippets
3. **Auto Rename Tag** - Automatically rename paired HTML/JSX tags
4. **Bracket Pair Colorizer** - Color matching brackets
5. **GitLens** - Enhanced Git capabilities
6. **Thunder Client** - API testing (optional)
7. **Error Lens** - Inline error display

### VSCode Settings
Create `.vscode/settings.json` in project root:
```json
{
  "typescript.updateImportsOnFileMove.enabled": "always",
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "emmet.includeLanguages": {
    "typescript": "html",
    "typescriptreact": "html"
  },
  "files.associations": {
    "*.css": "tailwindcss"
  },
  "tailwindCSS.includeLanguages": {
    "typescript": "html",
    "typescriptreact": "html"
  },
  "editor.quickSuggestions": {
    "strings": true
  }
}
```

### VSCode Extensions Configuration
Create `.vscode/extensions.json`:
```json
{
  "recommendations": [
    "ms-vscode.vscode-typescript-next",
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-json",
    "formulahendry.auto-rename-tag",
    "eamodio.gitlens"
  ]
}
```

## 🏃‍♂️ Running the Project

### Development Mode
```bash
# Start the Vite development server
npm run dev

# The app will be available at:
# http://localhost:3001/
```

### Production Testing
```bash
# Build the application
npm run build

# Start production server locally
npm run start

# The production app will be available at:
# http://localhost:8080/

# Test health endpoint
curl http://localhost:8080/health
```

### Available Scripts
```bash
npm run dev           # Vite development server (port 3001)
npm run build         # Build React app + compile TypeScript server
npm run start         # Start production Express server (port 8080)
npm run dev:server    # Test production server in development
npm run build:server  # Compile server.ts to server.js only
npm run preview       # Vite preview mode (alternative to start)
npm run lint          # Run ESLint for code quality
```

## 📁 Project Structure Overview

```
DashFrontEnd/
├── 📂 public/assets/static/     # Static assets (images, icons)
├── 📂 src/                      # React application source
│   ├── 📂 components/          # React components
│   │   ├── 📂 ui/              # Reusable UI components
│   │   ├── 📂 layout/          # Layout components (Header, Footer)
│   │   ├── 📂 trading/         # Trading-specific components
│   │   └── 📂 charts/          # Chart components
│   ├── 📂 pages/               # Page-level components
│   ├── 📂 hooks/               # Custom React hooks
│   ├── 📂 services/            # API services and external calls
│   ├── 📂 utils/               # Utility functions
│   ├── 📂 types/               # TypeScript type definitions
│   ├── 📂 constants/           # App constants and mock data
│   └── 📂 styles/              # Global styles and Tailwind
├── 📂 docs/                    # Project documentation
├── 📄 server.ts                # Express.js server (TypeScript)
├── 📄 vite.config.ts          # Vite configuration
├── 📄 tailwind.config.js      # Tailwind CSS configuration
├── 📄 package.json            # Dependencies and scripts
└── 📄 CLAUDE.md               # Development guidelines
```

## 🔧 Development Workflow

### 1. Start Development
```bash
# Always start with fresh dependencies
npm install

# Start the development server
npm run dev

# Open in browser: http://localhost:3001
```

### 2. Make Changes
- Edit files in `src/` directory
- Vite provides hot module replacement (HMR)
- Changes reflect immediately in browser
- TypeScript errors show in terminal and editor

### 3. Code Quality
```bash
# Check for linting errors
npm run lint

# Format code (if using Prettier)
npx prettier --write src/
```

### 4. Test Your Changes
```bash
# Build to ensure no production errors
npm run build

# Test production build locally
npm run start
```

## 🎨 Development Guidelines

### TypeScript
- Use strict TypeScript configuration
- Define proper interfaces for props and data
- Avoid `any` types - use specific types
- Use custom hooks for reusable logic

### React Patterns
- Use functional components with hooks
- Implement proper prop types with TypeScript interfaces
- Use `useState` and `useEffect` appropriately
- Follow component composition patterns

### Styling with TailwindCSS
- Use utility classes for styling
- Follow responsive design patterns (`sm:`, `md:`, `lg:`)
- Use consistent spacing and color schemes
- Leverage TailwindCSS configuration for custom values

### File Organization
- Group related components in directories
- Use index.ts files for clean imports
- Keep components small and focused
- Separate concerns (UI, logic, data)

## 🚨 Common Development Issues

### Port Already in Use
```bash
# Kill process on port 3001
lsof -ti:3001 | xargs kill -9

# Or use a different port
npm run dev -- --port 3002
```

### TypeScript Errors
```bash
# Clear TypeScript cache
rm -rf node_modules/.cache

# Restart TypeScript server in your editor
# VSCode: Cmd+Shift+P → "TypeScript: Restart TS Server"
# Zed: Restart the language server
```

### Module Resolution Issues
```bash
# Clear all caches and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Build Failures
```bash
# Check for TypeScript errors
npx tsc --noEmit

# Check Vite build specifically
npx vite build --mode development
```

## 📚 Learning Resources

### Project-Specific
- **[README.md](../README.md)** - Project overview and features
- **[CLAUDE.md](../CLAUDE.md)** - Development guidelines and boundaries
- **[PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md)** - Detailed architecture
- **[COMPONENT_API.md](COMPONENT_API.md)** - Component patterns

### Technology Stack
- **React**: [React Documentation](https://react.dev)
- **TypeScript**: [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- **Vite**: [Vite Guide](https://vitejs.dev/guide/)
- **TailwindCSS**: [Tailwind Documentation](https://tailwindcss.com/docs)
- **Express.js**: [Express Guide](https://expressjs.com/en/guide/routing.html)

## 🔍 Debugging Tips

### Browser DevTools
- **React DevTools**: Install browser extension for React debugging
- **Network Tab**: Monitor API calls and asset loading
- **Console**: Check for JavaScript errors and warnings
- **Sources**: Set breakpoints and debug TypeScript code

### Editor Debugging
- **Zed**: Use integrated terminal and language server diagnostics
- **VSCode**: Use integrated debugging with breakpoints
- Both editors show TypeScript errors inline

### Performance Monitoring
```bash
# Analyze bundle size
npm run build
# Check build output size in terminal

# Monitor development performance
# Check browser dev tools Performance tab
```

## ✅ Verification Checklist

After setup, verify everything works:

- [ ] Node.js 20.x installed and active
- [ ] Repository cloned successfully
- [ ] Dependencies installed without errors
- [ ] Development server starts on port 3001
- [ ] App loads in browser without console errors
- [ ] TypeScript compilation works (no red squiggles)
- [ ] Hot reload works when making changes
- [ ] Build process completes successfully
- [ ] Production server starts on port 8080
- [ ] Health endpoint responds at `/health`

## 🆘 Getting Help

### Internal Resources
1. **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** - Common issues and solutions
2. **[DEPLOYMENT.md](DEPLOYMENT.md)** - Production deployment guide
3. **Team Chat** - Ask questions in team channels

### External Resources
1. **Vite Issues**: Check [Vite GitHub Issues](https://github.com/vitejs/vite/issues)
2. **React Issues**: Check [React GitHub Issues](https://github.com/facebook/react/issues)
3. **TypeScript Issues**: Check [TypeScript GitHub Issues](https://github.com/microsoft/TypeScript/issues)

## 🎉 Welcome to the Team!

You're now ready to contribute to Dash Pro Frontend! Here's what you can do next:

1. **Explore the codebase** - Start with `src/pages/TradingDashboard.tsx`
2. **Make a small change** - Try updating a component or adding a feature
3. **Read the guidelines** - Review `CLAUDE.md` for project boundaries
4. **Ask questions** - Don't hesitate to reach out to the team

Happy coding! 🚀

---

*Last updated: September 2025*
*For questions about this guide, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md)*