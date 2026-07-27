# UI/UX Guidelines — Digital Voucher Platform

## Mobile-First Storefront

### Viewport & Layout
- Use `dvh` (dynamic viewport height) for full-screen modals
- Mobile-first breakpoints: `sm: 640px`, `md: 768px`, `lg: 1024px`
- Touch targets: minimum 44x44px with 16px minimum text to prevent iOS zoom

### Typography
```css
.text-base { font-size: 16px; line-height: 1.5; }  /* Prevent iOS zoom */
.text-lg   { font-size: 18px; line-height: 1.4; }
.text-xl   { font-size: 20px; line-height: 1.3; }
```

### Navigation
- Hamburger menu for mobile (slide-over panel)
- Persistent bottom bar for quick access
- Search as modal overlay

### Product Grid
- Masonry layout with 2 columns on mobile, 3-4 on desktop
- Card hover states: subtle shadow, rounded corners
- "Out of Stock" badges with disabled styling

### Variant Selection
```
Tile Grid Pattern:
┌─────────┐  ┌─────────┐
│  1 Mth  │  │  6 Mo   │
│ $2.50   │  │ $12.00  │
└─────────┘  └─────────┘
```
- Tap to select, visual checkmark overlay
- Disabled state: grayscale + opacity-50

### Checkout Flow
1. Variant selection → WhatsApp number input
2. Wallet choice (Bankily/Sedad) → Payment instructions
3. Receive number → Upload receipt screenshot
4. Confirmation screen → Status tracking

### Payment Instructions Display
```
┌─────────────────────────┐
│ Transfer to:           │
│ 1234 5678 9012         │
│                        │
│ Amount: 1000 MRU       │
│                        │
│ Screenshot → Upload    │
└─────────────────────────┘
```

## Desktop Admin Dashboard

### Layout
- Protected route at `/admin` with Supabase Auth gate
- Sidebar navigation: Products, Orders, Inventory, Settings
- Top bar: Live USD-MRU rate, user avatar, notifications

### Live Exchange Rate
- Fetches from: `https://v6.exchangerate-api.com/v6/{key}/latest/USD`
- Display format: `1 USD = 65.80 MRU (658.0 MRO)`
- Auto-refresh every 5 minutes

### Smart Margin Editor
```
┌─────────────────────────┐
│ Retail Price: 1000 MRU  │
│ Cost: $15.20 USD        │
│ ─────────────────────── │
│ Est. Profit: 24.6%      │ ← Real-time calculation
│ Net: 823.2 MRU          │
└─────────────────────────┘
```

### Approval Queue
Split-screen layout:
```
┌──────────────┬──────────────┐
│ Order #123   │ Receipt      │
│ WhatsApp:    │ ┌──────────┐ │
│ +222 33 44 55│ │  Image   │ │
│ Amount: 1000 │ └──────────┘ │
│              │              │
│ [ Approve ]  │ [ Reject ]   │
└──────────────┴──────────────┘
```

### Bulk Inventory Upload
```
Paste codes (one per line):
─────────────────────────
ABCD123456789012
EFGH345678901234
IJKL567890123456
...
```
- Deduplicates automatically
- Validates 16-character alphanumeric
- Shows success/failure count

## Design System

### Colors
```
Primary:   #111111 (near-black)
Background: #f8f8f8 (off-white)
Accent:    #5a8b74 (sage green)
Success:   #22c55e
Error:     #ef4444
Warning:   #f59e0b
```

### Spacing Scale
```
xs: 0.25rem  (4px)
sm: 0.5rem   (8px)
md: 1rem     (16px)
lg: 1.5rem   (24px)
xl: 2rem     (32px)
```

### Components
- Buttons: Primary (filled), Secondary (outline), Tertiary (ghost)
- Cards: Rounded corners, subtle shadow, hover lift
- Inputs: Consistent height (40px), 16px text, clear focus states
- Badges: Rounded pill, color-coded by status

### Animations
- Duration: 150ms ease-in-out
- Subtle scale on tap (0.98)
- Fade in for modals
- Slide in for mobile menu