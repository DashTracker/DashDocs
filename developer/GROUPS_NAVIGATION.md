# Groups Navigation System - Complete Guide

*Implementation completed: September 19, 2025*

## 🎯 Overview

The Groups tab implements a **3-level drill-down navigation system** allowing users to explore trading groups, their members, and individual call histories.

## 🗺️ Navigation Flow

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Groups List │────│Group Detail │────│ User Detail │
│   (Level 1) │    │  (Level 2)  │    │  (Level 3)  │
└─────────────┘    └─────────────┘    └─────────────┘
      8 groups    →    6 users    →    5 calls/user
```

## 📋 Level 1: Groups List (`GroupsTable`)

### Purpose
Display overview of all trading groups with performance metrics.

### Columns
| Column | Description | Data Range |
|--------|-------------|------------|
| Group | Name + verified status | Alpha Hunters, Moon Chasers, etc. |
| Calls | Total calls made | 623 - 2,156 |
| 24h W/R | 24-hour winrate | 25% - 85% |
| 7d W/R | 7-day winrate | 25% - 85% |
| 30d W/R | 30-day winrate | 25% - 85% |
| All Time W/R | Lifetime winrate | 25% - 85% |
| Avg % Gain | Average gain per call | 76.5% - 267.3% |
| Members | Group member count | 891 - 4,892 |

### Mock Data (8 Groups)
```typescript
const mockGroups = [
  {
    id: '1', name: 'Alpha Hunters', totalCalls: 1247,
    winrate24h: 72, winrate7d: 68, winrate30d: 64, winrateAllTime: 58,
    avgGainPerCall: 156.8, members: 2834, isVerified: true
  },
  // ... 7 more groups
];
```

### Interaction
- **Click any group** → Navigate to Level 2 (Group Detail)
- **Color coding:** Green (70%+), Yellow (50-69%), Red (<50%)

## 👥 Level 2: Group Detail (`GroupDetail`)

### Purpose
Show all users within a selected group as a table list.

### Header
- Back button (← arrow)
- Group name and member count
- Group stats summary (6 cards)

### Stats Summary Cards
- **Avg Win Rate** - Average of all users in group
- **Total Calls** - Sum of all user calls
- **Total Wins** - Sum of all user wins
- **Best Call** - Highest peak PNL in group
- **Active Calls** - Current active calls
- **Total PNL** - Combined PNL of all users

### User Table Columns
| Column | Description | Data Type |
|--------|-------------|-----------|
| Caller | Avatar + name | Jack Degen, Crypto King, etc. |
| Win Rate | User's win percentage | 45.2% - 91.2% |
| Calls | Total calls made | 68 - 203 |
| Wins | Number of wins | 58 - 147 |
| Best Call | Highest gain achieved | 98.7% - 312.8% |
| Streak | Current win streak | 0 - 12 |
| Rep | Reputation score | 52 - 95 /100 |
| Active/Dead | Active vs dead calls | "X active, Y dead" |
| PNL | Current + peak PNL | Current: 234.6% - 2104.5% |

### Mock Data (6 Users per Group)
```typescript
const mockUsers = [
  {
    id: '1', name: 'Jack Degen', avatar: '👤',
    winRate: 87.5, totalCalls: 156, wins: 136,
    bestCall: 245.7, streak: 8, reputation: 95,
    activeCalls: 12, deadCalls: 8,
    totalPNL: 1847.3, peakPNL: 2156.8
  },
  // ... 5 more users
];
```

### Interaction
- **Back button** → Return to Groups List
- **Click any user** → Navigate to Level 3 (User Detail)

## 📞 Level 3: User Detail (`UserDetail`)

### Purpose
Display complete call history for a selected user with filtering options.

### Header
- Back button (← arrow)
- User name and group context
- Call count summary

### Stats Cards (6 cards matching design)
- **Win Rate** (Green border) - User's overall winrate
- **Total Calls** (Blue border) - Total number of calls
- **Wins** (Green border) - Number of winning calls
- **Best Call** (Yellow border) - Highest % gain achieved
- **Streak** (Blue border) - Current win streak
- **Reputation** (Purple border) - Reputation score /100

### Filter Tabs
- **ALL (5)** - Show all calls
- **ACTIVE (2)** - Show only active calls
- **WIN (2)** - Show only winning calls
- **DEAD (1)** - Show only dead calls

### Call History Table
| Column | Description | Example |
|--------|-------------|---------|
| Token | Logo + symbol + name | ⚖️ PLB "Petty Lawsuit Bot" |
| Status | WIN/ACTIVE/DEAD badge | Color-coded status |
| Current PNL | Current gain/loss | +2.7% (1.03x) |
| Peak PNL | Highest achieved | +167.1% |
| Market Cap | Current + called at | $85.37K / Called @ $83.12K |
| Entry Info | Entry vs current price | $0.001234 → $0.001267 |
| Time | When call was made | "18d ago" |

### Mock Data (5 Calls per User)
```typescript
const mockCalls = [
  {
    id: '1', tokenName: 'Petty Lawsuit Bot', tokenSymbol: 'PLB',
    logo: '⚖️', status: 'WIN',
    currentPNL: 2.7, peakPNL: 167.1,
    initialCap: 83120, currentCap: 85370,
    timeAgo: '18d ago', multiplier: 1.03
  },
  // ... 4 more calls
];
```

### Status Logic
- **WIN**: PNL reached 2x+ at some point (peak ≥ 100%)
- **ACTIVE**: Currently tracking, moderate gains
- **DEAD**: Significant losses, likely rugpull

## 🔧 Technical Implementation

### State Management in `TradingDashboard`
```typescript
// Navigation state
const [groupsView, setGroupsView] = useState<'list' | 'detail' | 'user'>('list');
const [selectedGroup, setSelectedGroup] = useState<{id: string, name: string} | null>(null);
const [selectedUser, setSelectedUser] = useState<{id: string, name: string} | null>(null);

// Navigation handlers
const handleGroupClick = (groupId: string, groupName: string) => {
  setSelectedGroup({ id: groupId, name: groupName });
  setGroupsView('detail');
};

const handleUserClick = (userId: string, userName: string) => {
  setSelectedUser({ id: userId, name: userName });
  setGroupsView('user');
};

const handleBackToGroups = () => {
  setGroupsView('list');
  setSelectedGroup(null);
  setSelectedUser(null);
};

const handleBackToGroupDetail = () => {
  setGroupsView('detail');
  setSelectedUser(null);
};
```

### Conditional Rendering
```typescript
{activeTab === 'Groups' ? (
  <>
    {groupsView === 'list' && (
      <GroupsTable onGroupClick={handleGroupClick} />
    )}
    {groupsView === 'detail' && selectedGroup && (
      <GroupDetail
        groupName={selectedGroup.name}
        onBack={handleBackToGroups}
        onUserClick={handleUserClick}
      />
    )}
    {groupsView === 'user' && selectedUser && selectedGroup && (
      <UserDetail
        userId={selectedUser.id}
        userName={selectedUser.name}
        groupName={selectedGroup.name}
        onBack={handleBackToGroupDetail}
      />
    )}
  </>
) : (
  <TokenTable tokens={tokens} />
)}
```

### Props Interface
```typescript
// GroupsTable props
interface GroupsTableProps {
  onGroupClick: (groupId: string, groupName: string) => void;
}

// GroupDetail props
interface GroupDetailProps {
  groupName: string;
  onBack: () => void;
  onUserClick: (userId: string, userName: string) => void;
}

// UserDetail props
interface UserDetailProps {
  userId: string;
  userName: string;
  groupName: string;
  onBack: () => void;
}
```

## 🎨 Design Guidelines

### Color Coding
- **Win Rates:** Green (≥80%), Yellow (60-79%), Red (<60%)
- **Status Badges:** Green (WIN), Blue (ACTIVE), Red (DEAD)
- **PNL Values:** Green (positive), Red (negative)

### Typography
- **Headers:** Bold white text
- **Values:** Colored based on performance
- **Meta info:** Gray text for secondary information

### Spacing
- **Compact rows:** 48px height for table rows
- **Consistent gaps:** 12px between grid columns
- **Cards:** 3-4px padding with colored borders

## 🔀 Navigation Rules

### Tab Switching
- Switching away from Groups tab **resets navigation state**
- Returns to Groups List when re-entering Groups tab
- Preserves TokenTable state for other tabs

### Back Button Behavior
- **Level 3 → Level 2:** Keep group selection, clear user selection
- **Level 2 → Level 1:** Clear both group and user selections
- **Visual:** Left arrow icon with hover states

### Error Handling
- Graceful fallback if data is missing
- Proper null checks for selected group/user
- Maintains navigation state integrity

---

**Implementation Status:** ✅ Complete and functional
**Last Tested:** September 19, 2025
**Performance:** Excellent with mock data, ready for API integration