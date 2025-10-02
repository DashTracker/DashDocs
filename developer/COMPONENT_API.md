# Component API Reference

*Last Updated: September 19, 2025*

## UI Components

### Button Component

Flexible button component with multiple variants and sizes.

```typescript
interface ButtonProps {
  children: React.ReactNode;
  variant?: 'primary' | 'secondary' | 'success' | 'danger' | 'buy';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  className?: string;
  onClick?: () => void;
}
```

**Usage Examples:**
```jsx
<Button variant="primary" size="lg">Primary Action</Button>
<Button variant="buy" size="sm" onClick={handleBuy}>Buy</Button>
<Button variant="secondary" disabled>Disabled</Button>
```

### Badge Component

Status indicator component for displaying price changes and token information.

```typescript
interface BadgeProps {
  children: React.ReactNode;
  variant?: 'success' | 'danger' | 'warning' | 'info' | 'neutral';
  size?: 'sm' | 'md' | 'lg';
  className?: string;
}
```

**Usage Examples:**
```jsx
<Badge variant="success">+24.9%</Badge>
<Badge variant="danger">-19.26%</Badge>
<Badge variant="info" size="md">Verified</Badge>
```

## Layout Components

### Header Component

Main navigation header with search, branding, and user controls.

```typescript
interface HeaderProps {
  // No props required - fully self-contained
}
```

**Features:**
- Dash Pro branding with logo
- Navigation menu (Discover, Pulse, Trackers, etc.)
- Search functionality
- User menu and portfolio indicators
- Deposit button

## Trading Components

### TokenTable Component

Enhanced Axiom Pro-style trading interface with comprehensive token information.

```typescript
interface TokenTableProps {
  tokens: Token[];
}
```

**Features:**
- **Compact design:** Optimized spacing matching Axiom Pro
- **Enhanced Pair Info:** 4-row structure with ticker, name, age, social icons
- **WIN indicator:** Shows green "WIN" for 2x+ gains
- **Mini charts:** 60x20px SVG sparklines
- **CALLER column:** Name, fire emoji, winrate, reputation
- **PNL column:** Current + peak PNL with rocket emoji
- **Initial market cap:** "Called @ $X" display
- **Social integration:** Twitter, website, telegram, X search links

### TradingDashboard Component

Complete trading dashboard with multi-tab navigation and drill-down functionality.

```typescript
interface TradingDashboardProps {
  // No props required - manages its own state
}
```

**Features:**
- **Tab navigation:** Trending, Groups, DEX Screener, Pump Live
- **Groups drill-down:** 3-level navigation (Groups → Users → Calls)
- **Time filter controls:** 1m, 5m, 30m, 1h
- **State management:** Handles navigation between different views
- **Real-time updates:** Token price simulation

## Groups System Components

### GroupsTable Component

Overview table of all trading groups with performance metrics.

```typescript
interface GroupsTableProps {
  onGroupClick: (groupId: string, groupName: string) => void;
}
```

**Features:**
- 8 trading groups with realistic data
- Winrate tracking (24h, 7d, 30d, all-time)
- Member counts and call statistics
- Color-coded performance indicators
- Click to drill down to group details

**Usage:**
```jsx
<GroupsTable onGroupClick={(id, name) => console.log(`Selected: ${name}`)} />
```

### GroupDetail Component

Detailed view of users within a selected trading group.

```typescript
interface GroupDetailProps {
  groupName: string;
  onBack: () => void;
  onUserClick: (userId: string, userName: string) => void;
}
```

**Features:**
- **Group stats summary:** 6 overview cards
- **User table:** Complete user performance metrics
- **Back navigation:** Return to groups list
- **User drill-down:** Click users to view call history

**Usage:**
```jsx
<GroupDetail
  groupName="Alpha Hunters"
  onBack={() => setView('list')}
  onUserClick={(id, name) => setSelectedUser({id, name})}
/>
```

### UserDetail Component

Complete call history and statistics for an individual user.

```typescript
interface UserDetailProps {
  userId: string;
  userName: string;
  groupName: string;
  onBack: () => void;
}
```

**Features:**
- **Stats cards:** Win rate, calls, wins, best call, streak, reputation
- **Filter tabs:** ALL, ACTIVE, WIN, DEAD
- **Call history table:** Complete token call tracking
- **Status indicators:** WIN/ACTIVE/DEAD badges
- **PNL tracking:** Current vs peak performance

**Usage:**
```jsx
<UserDetail
  userId="1"
  userName="Jack Degen"
  groupName="Alpha Hunters"
  onBack={() => setView('detail')}
/>
```

## Chart Components

### MiniChart Component

Compact SVG sparkline charts for token price visualization.

```typescript
interface MiniChartProps {
  data: number[];
  color: 'green' | 'red';
  className?: string;
}
```

**Features:**
- **Compact size:** 60x20px SVG
- **Dynamic coloring:** Green for gains, red for losses
- **Smooth lines:** Polyline rendering
- **Performance optimized:** Lightweight rendering

**Usage:**
```jsx
<MiniChart
  data={[0.8, 1.2, 0.9, 1.5, 1.1, 1.8, 1.3, 2.1]}
  color="green"
/>
```

## Custom Hooks

### useTokens Hook

Primary hook for token data management with real-time updates.

```typescript
interface UseTokensReturn {
  tokens: Token[];
  loading: boolean;
  filterTokens: (filters: TokenFilter) => Token[];
  sortTokens: (tokens: Token[], sortBy: keyof Token, order?: 'asc' | 'desc') => Token[];
}

function useTokens(): UseTokensReturn
```

**Usage:**
```jsx
const { tokens, loading, filterTokens, sortTokens } = useTokens();

if (loading) return <div>Loading...</div>;

const filteredTokens = filterTokens({
  minMarketCap: 10000,
  trending: 'up'
});
```

## Service APIs

### TokenService

Central service for token data management and real-time updates.

```typescript
class TokenService {
  getTokens(): Token[]
  subscribe(callback: (tokens: Token[]) => void): () => void
  startPriceUpdates(): void
  filterTokens(filters: TokenFilter): Token[]
  sortTokens(tokens: Token[], sortBy: keyof Token, order?: 'asc' | 'desc'): Token[]
}
```

**Usage:**
```typescript
const tokens = tokenService.getTokens();

const unsubscribe = tokenService.subscribe((updatedTokens) => {
  setTokens(updatedTokens);
});

tokenService.startPriceUpdates();
```

## Type Definitions

### Core Types

```typescript
interface Token {
  id: string;
  name: string;
  symbol: string;
  logo: string;
  marketCap: number;
  liquidity: number;
  volume: number;
  price: number;
  priceChange: number;
  priceChangePercent: number;
  transactions: number;
  holders: number;
  age: string;
  isVerified: boolean;
  riskScore: number;
  trending: 'up' | 'down' | 'stable';
}

interface TimeFilter {
  label: string;
  value: '1m' | '5m' | '30m' | '1h' | '4h' | '1d';
}

interface Portfolio {
  totalValue: number;
  totalPnL: number;
  totalPnLPercent: number;
  positions: Position[];
}
```

## Utility Functions

### Formatters

Currency, number, and time formatting utilities.

```typescript
// Currency formatting
formatCurrency(30600) // "$30.60K"
formatCurrency(2210000) // "$2.21M"

// Percentage formatting
formatPercentage(24.9) // "+24.90%"
formatPercentage(-19.26) // "-19.26%"

// Price formatting
formatPrice(0.0000156) // "0.000016"
formatPrice(0.000234) // "0.000234"

// Number formatting
formatNumber(1140) // "1.1K"
formatNumber(1688000) // "1.7M"

// Time formatting
formatTimeAgo("2024-01-01T10:00:00Z") // "2h" or "1d"
```

## Styling Guidelines

### TailwindCSS Classes

Commonly used utility classes for consistent styling:

```css
/* Buttons */
.btn-primary: bg-blue-600 hover:bg-blue-700 text-white font-medium py-2 px-4 rounded transition-colors
.btn-secondary: bg-gray-700 hover:bg-gray-600 text-white font-medium py-2 px-4 rounded transition-colors

/* Tables */
.table-row: border-b border-gray-700 hover:bg-gray-800 transition-colors

/* Inputs */
.input-field: bg-gray-800 border border-gray-600 rounded px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-blue-500
```

### Color Usage

```css
/* Price Changes */
.price-up: text-green-400
.price-down: text-red-400
.price-neutral: text-gray-400

/* Status Indicators */
.verified: text-blue-400
.warning: text-yellow-400
.risk-high: text-red-400
.risk-low: text-green-400
```

## Configuration

### Vite Configuration

```typescript
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  server: {
    port: 3001 // Custom port configuration
  }
})
```

### TailwindCSS Configuration

```javascript
// tailwind.config.js
module.exports = {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {
      colors: {
        primary: { /* custom blue palette */ },
        gray: { /* extended gray palette */ }
      }
    }
  }
}
```

## Development Scripts

```bash
# Development
npm run dev          # Start dev server on port 3001

# Production
npm run build        # Build optimized bundle
npm run preview      # Preview production build

# Quality
npm run lint         # Run ESLint
npm run type-check   # TypeScript checking
```