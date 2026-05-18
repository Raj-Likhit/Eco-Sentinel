# ECO-SENTINEL Theme Design - Light/Dark Mode

## Color Scheme

### Dark Mode (Current - Default)
**Background Colors:**
- Primary BG: `#05080a` (very dark blue-black)
- Secondary BG: `#0b0e11` (dark gray-blue)
- Tertiary BG: `#07090c` (ticker background)
- Card BG: `rgba(255,255,255,0.02)` (subtle white overlay)

**Text Colors:**
- Primary Text: `#ffffff` (white)
- Secondary Text: `rgba(255,255,255,0.7)` (70% white)
- Tertiary Text: `rgba(255,255,255,0.4)` (40% white)
- Muted Text: `rgba(255,255,255,0.25)` (25% white)

**Border Colors:**
- Primary Border: `rgba(255,255,255,0.07)` (7% white)
- Secondary Border: `rgba(255,255,255,0.05)` (5% white)
- Card Border: `rgba(255,255,255,0.06)` (6% white)

**Status Colors:**
- Critical: `#ef4444` (red-500)
- Warning: `#f59e0b` (amber-500)
- Normal: `#10b981` (emerald-500)
- Info: `#3b82f6` (blue-500)

### Light Mode (New)
**Background Colors:**
- Primary BG: `#f8fafc` (slate-50 - very light gray)
- Secondary BG: `#f1f5f9` (slate-100 - light gray)
- Tertiary BG: `#e2e8f0` (slate-200 - ticker background)
- Card BG: `#ffffff` (pure white)

**Text Colors:**
- Primary Text: `#0f172a` (slate-900 - very dark)
- Secondary Text: `#334155` (slate-700 - dark gray)
- Tertiary Text: `#64748b` (slate-500 - medium gray)
- Muted Text: `#94a3b8` (slate-400 - light gray)

**Border Colors:**
- Primary Border: `#e2e8f0` (slate-200)
- Secondary Border: `#cbd5e1` (slate-300)
- Card Border: `#e2e8f0` (slate-200)

**Status Colors (Same as Dark Mode):**
- Critical: `#ef4444` (red-500)
- Warning: `#f59e0b` (amber-500)
- Normal: `#10b981` (emerald-500)
- Info: `#3b82f6` (blue-500)

**Accent Adjustments for Light Mode:**
- Critical BG: `rgba(239, 68, 68, 0.1)` (red with 10% opacity)
- Warning BG: `rgba(245, 158, 11, 0.1)` (amber with 10% opacity)
- Normal BG: `rgba(16, 185, 129, 0.1)` (emerald with 10% opacity)

## Implementation Strategy

### 1. Context Provider
Create a ThemeContext to manage theme state globally

### 2. CSS Variables
Use CSS custom properties for dynamic color switching

### 3. Tailwind Classes
Use conditional classes based on theme state

### 4. Component Updates
Update all components to use theme-aware colors:
- PremiumDashboard (main container)
- TopBar (header)
- Sidebar (left panel)
- MapPanel (center map)
- ForensicPanel (right panel)
- MetricCard
- AlertRow
- AlertFeed

## Toggle Button Design

**Dark Mode Toggle:**
- Icon: Moon (🌙)
- Position: Top right, next to LIVE indicator
- Style: Subtle border, hover effect

**Light Mode Toggle:**
- Icon: Sun (☀️)
- Position: Same location
- Style: Matches light theme aesthetic

## CSS Variable Mapping

```css
:root {
  /* Dark Mode (Default) */
  --bg-primary: #05080a;
  --bg-secondary: #0b0e11;
  --bg-tertiary: #07090c;
  --bg-card: rgba(255,255,255,0.02);
  
  --text-primary: #ffffff;
  --text-secondary: rgba(255,255,255,0.7);
  --text-tertiary: rgba(255,255,255,0.4);
  --text-muted: rgba(255,255,255,0.25);
  
  --border-primary: rgba(255,255,255,0.07);
  --border-secondary: rgba(255,255,255,0.05);
  --border-card: rgba(255,255,255,0.06);
}

[data-theme="light"] {
  /* Light Mode */
  --bg-primary: #f8fafc;
  --bg-secondary: #f1f5f9;
  --bg-tertiary: #e2e8f0;
  --bg-card: #ffffff;
  
  --text-primary: #0f172a;
  --text-secondary: #334155;
  --text-tertiary: #64748b;
  --text-muted: #94a3b8;
  
  --border-primary: #e2e8f0;
  --border-secondary: #cbd5e1;
  --border-card: #e2e8f0;
}
```

## Components to Update

1. **PremiumDashboard.tsx** - Main container background
2. **TopBar** - Add theme toggle button
3. **Sidebar** - Background and borders
4. **MapPanel** - Background and borders
5. **ForensicPanel** - Background, text, borders
6. **MetricCard** - Background and text
7. **AlertRow** - Background and hover states
8. **AlertFeed** - Background
9. **Ticker** - Background and text

## Persistence

Store theme preference in localStorage:
```typescript
localStorage.setItem('eco-sentinel-theme', 'light' | 'dark')
```
