# Quick Reference - Dash Pro Frontend

*Instant overview for development resumption*

## 🚀 **Current Status: FULLY FUNCTIONAL**

### Development Server
```bash
cd DashFrontEnd && npm run dev
# → http://localhost:3001
```

## 📱 **Main Features**

### **Trending Tab (Token Trading)**
- **Axiom Pro-style compact table**
- Columns: Pair Info, Chart, Market Cap, Liquidity, Volume, TXNS, **CALLER**, **PNL**, Audit Log, Action
- Enhanced features: WIN indicator, social links, initial mcap, mini charts

### **Groups Tab (3-Level Navigation)**
```
Groups List → Group Detail → User Detail
 (8 groups)   (6 users)     (5 calls)
```

## 🔧 **Key Components**

| Component | Purpose | Location |
|-----------|---------|----------|
| `TokenTable` | Main trading interface | `src/components/trading/TokenTable.tsx` |
| `GroupsTable` | Groups overview | `src/components/trading/GroupsTable.tsx` |
| `GroupDetail` | Users in group | `src/components/trading/GroupDetail.tsx` |
| `UserDetail` | User call history | `src/components/trading/UserDetail.tsx` |
| `MiniChart` | SVG sparklines | `src/components/charts/MiniChart.tsx` |
| `TradingDashboard` | Main container | `src/pages/TradingDashboard.tsx` |

## 🎯 **Navigation State (TradingDashboard)**

```typescript
// Groups drill-down navigation
const [groupsView, setGroupsView] = useState<'list' | 'detail' | 'user'>('list');
const [selectedGroup, setSelectedGroup] = useState<{id: string, name: string} | null>(null);
const [selectedUser, setSelectedUser] = useState<{id: string, name: string} | null>(null);
```

## 💾 **Mock Data Structure**

### Groups (8 items)
```typescript
{
  id, name, totalCalls, winrate24h, winrate7d, winrate30d,
  winrateAllTime, avgGainPerCall, members, isVerified
}
```

### Users (6 per group)
```typescript
{
  id, name, avatar, winRate, totalCalls, wins, bestCall,
  streak, reputation, activeCalls, deadCalls, totalPNL, peakPNL
}
```

### Calls (5 per user)
```typescript
{
  id, tokenName, tokenSymbol, logo, status: 'WIN'|'ACTIVE'|'DEAD',
  currentPNL, peakPNL, initialCap, currentCap, timeAgo, multiplier
}
```

## ⚡ **Quick Tasks**

### Add New Group
1. Edit `src/components/trading/GroupsTable.tsx`
2. Add to `mockGroups` array
3. Ensure realistic winrate ranges (25-85%)

### Add New User to Group
1. Edit `src/components/trading/GroupDetail.tsx`
2. Add to `mockUsers` array
3. Maintain 6 users per group

### Add New Call to User
1. Edit `src/components/trading/UserDetail.tsx`
2. Add to `mockCalls` array
3. Status logic: WIN (peak ≥100%), ACTIVE (moderate), DEAD (loss)

### Modify Table Columns
1. Update grid layout: `grid-cols-12`
2. Adjust `col-span-X` values to sum to 12
3. Update header in same file

## 🎨 **Design System**

### Colors
- **Win rates:** Green (≥70%), Yellow (50-69%), Red (<50%)
- **PNL:** Green (positive), Red (negative)
- **Status:** Green (WIN), Blue (ACTIVE), Red (DEAD)

### Spacing
- **Row height:** 64px (min-h-16)
- **Icon size:** 56px (w-14 h-14)
- **Grid gap:** 12px (gap-3)

### Text Sizes (Standard as of September 24, 2025)
- **Base text:** `text-[12px]` - All tables, labels, buttons, modals
- **Headers:** `text-[14px]` - Section headers, important values
- **Small text:** `text-[10px]` - Secondary info, metadata, counters
- **Large buttons:** `text-base` (16px) - Main action buttons (Buy/Sell)
- **Icons/emojis:** `text-[13px]` - Better visibility

### Layout Standards
- **Right sidebar:** `w-[350px]` - Fixed width (doesn't resize with browser)
- **Left section:** `flex-1` - Responsive (adjusts with browser size)
- **Modals:** `max-w-3xl` - Centered on screen

## 🔄 **Real-time Features**
- Price updates every 3 seconds
- Dynamic trend indicators
- Responsive color changes
- Mock data simulation

## 🧪 **Testing Navigation**
1. Start dev server
2. Go to Groups tab
3. Click any group → See users list
4. Click any user → See call history
5. Use back buttons to navigate up

## 📝 **Common Modifications**

### Change Tab Name
- Edit `tabs` array in `TradingDashboard.tsx`
- Update conditional rendering logic

### Add Table Column
1. Increase `grid-cols-X` number
2. Add header in table header section
3. Add data column in table body
4. Adjust other `col-span` values

### Modify Winrate Logic
- WIN indicator: `token.priceChangePercent >= 100`
- Color coding functions in each component
- Realistic ranges: 25-85% for groups, 45-91% for users

---

**⚡ Ready for:**
- Backend API integration
- Additional features
- Production deployment
- Real data replacement