# Theme Implementation Status

## ✓ Completed

### 1. Theme Context & Provider
- ✓ Created `frontend/src/context/ThemeContext.tsx`
- ✓ Implements theme state management
- ✓ Persists theme to localStorage
- ✓ Provides `useTheme()` hook

### 2. CSS Variables System
- ✓ Updated `frontend/src/app/globals.css`
- ✓ Added comprehensive CSS variables for both themes
- ✓ Dark mode (default): `#05080a` backgrounds
- ✓ Light mode: `#f8fafc` backgrounds
- ✓ All status colors defined
- ✓ Scrollbar colors themed

### 3. Theme Toggle Button
- ✓ Created `frontend/src/components/ThemeToggle.tsx`
- ✓ Sun icon for light mode
- ✓ Moon icon for dark mode
- ✓ Hover effects
- ✓ Accessibility labels

### 4. Integration
- ✓ Added ThemeProvider to dashboard page
- ✓ Added ThemeToggle button to PremiumDashboard topbar
- ✓ Updated topbar to use CSS variables
- ✓ Updated ticker to use CSS variables

## ⏳ Partially Complete

### 5. Component Updates
- ✓ PremiumDashboard - topbar and ticker updated
- ⏳ PremiumDashboard - sidebar needs update
- ⏳ PremiumDashboard - map panel needs update
- ⏳ ForensicPanel - needs full update
- ⏳ MetricCard - needs update
- ⏳ AlertRow - needs update
- ⏳ MapPanel - needs update

## 📋 TODO (Quick Fixes)

### Remaining Components to Update

1. **Sidebar** (`PremiumDashboard.tsx` lines ~250-280)
   - Replace `border-white/[0.07]` with `style={{ borderRight: '1px solid var(--border-primary)' }}`
   - Replace `border-white/[0.05]` with `style={{ borderBottom: '1px solid var(--border-secondary)' }}`
   - Replace `text-white/30` with `style={{ color: 'var(--text-tertiary)' }}`
   - Replace `text-white/20` with `style={{ color: 'var(--text-muted)' }}`
   - Replace `text-white/25` with `style={{ color: 'var(--text-muted)' }}`

2. **Map Panel** (`PremiumDashboard.tsx` lines ~290-310)
   - Replace `border-white/[0.07]` with `style={{ borderRight: '1px solid var(--border-primary)' }}`
   - Replace `border-white/[0.05]` with `style={{ borderBottom: '1px solid var(--border-secondary)' }}`
   - Replace `text-white/30` with `style={{ color: 'var(--text-tertiary)' }}`

3. **Right Panel** (`PremiumDashboard.tsx` lines ~320-330)
   - Replace `border-white/[0.05]` with `style={{ borderBottom: '1px solid var(--border-secondary)' }}`
   - Replace `text-white/30` with `style={{ color: 'var(--text-tertiary)' }}`

4. **ForensicPanel** (`frontend/src/components/forensic/ForensicPanel.tsx`)
   - Replace all `text-white/XX` with CSS variables
   - Replace all `bg-white/[0.XX]` with CSS variables
   - Replace all `border-white/[0.XX]` with CSS variables
   - Update card backgrounds to use `var(--bg-card)`

5. **MetricCard** (`frontend/src/components/forensic/MetricCard.tsx`)
   - Replace `bg-[#05080a]` with `style={{ background: 'var(--bg-primary)' }}`
   - Replace `border-white/[0.06]` with `style={{ border: '1px solid var(--border-card)' }}`
   - Replace text colors with CSS variables

6. **AlertRow** (`frontend/src/components/forensic/AlertRow.tsx`)
   - Replace hover backgrounds with CSS variables
   - Replace text colors with CSS variables
   - Replace border colors with CSS variables

## 🎨 Color Scheme Reference

### Dark Mode (Default)
```css
--bg-primary: #05080a
--bg-secondary: #0b0e11
--bg-tertiary: #07090c
--bg-card: rgba(255, 255, 255, 0.02)

--text-primary: #ffffff
--text-secondary: rgba(255, 255, 255, 0.7)
--text-tertiary: rgba(255, 255, 255, 0.4)
--text-muted: rgba(255, 255, 255, 0.25)

--border-primary: rgba(255, 255, 255, 0.07)
--border-secondary: rgba(255, 255, 255, 0.05)
--border-card: rgba(255, 255, 255, 0.06)
```

### Light Mode
```css
--bg-primary: #f8fafc
--bg-secondary: #f1f5f9
--bg-tertiary: #e2e8f0
--bg-card: #ffffff

--text-primary: #0f172a
--text-secondary: #334155
--text-tertiary: #64748b
--text-muted: #94a3b8

--border-primary: #e2e8f0
--border-secondary: #cbd5e1
--border-card: #e2e8f0
```

## 🚀 Quick Implementation Guide

### Step 1: Update Remaining Sections in PremiumDashboard

Replace all instances of:
- `border-white/[0.07]` → `style={{ borderRight/Left/Top/Bottom: '1px solid var(--border-primary)' }}`
- `border-white/[0.05]` → `style={{ borderBottom: '1px solid var(--border-secondary)' }}`
- `bg-[#05080a]` → `style={{ background: 'var(--bg-primary)' }}`
- `text-white/30` → `style={{ color: 'var(--text-tertiary)' }}`
- `text-white/25` → `style={{ color: 'var(--text-muted)' }}`
- `text-white/20` → `style={{ color: 'var(--text-muted)' }}`

### Step 2: Update ForensicPanel

```typescript
// Replace hardcoded colors with CSS variables
<div style={{ background: 'var(--bg-card)', border: '1px solid var(--border-card)' }}>
  <div style={{ color: 'var(--text-tertiary)' }}>LABEL</div>
  <div style={{ color: 'var(--text-primary)' }}>VALUE</div>
</div>
```

### Step 3: Update MetricCard

```typescript
<div style={{ 
  background: 'var(--bg-primary)', 
  border: '1px solid var(--border-card)' 
}}>
  <div style={{ color: 'var(--text-tertiary)' }}>{label}</div>
  <div style={{ color }}>{value}</div>
</div>
```

### Step 4: Update AlertRow

```typescript
<div 
  style={{ 
    background: active ? 'var(--bg-card)' : 'transparent',
    borderLeft: active ? '2px solid var(--accent-green)' : '2px solid transparent'
  }}
  onMouseEnter={(e) => e.currentTarget.style.background = 'var(--bg-card)'}
  onMouseLeave={(e) => e.currentTarget.style.background = active ? 'var(--bg-card)' : 'transparent'}
>
```

## 🧪 Testing

### Test Dark Mode (Default)
1. Open dashboard: http://localhost:7475/dashboard
2. Verify dark backgrounds (#05080a)
3. Verify white text
4. Verify borders are subtle

### Test Light Mode
1. Click sun icon in topbar
2. Verify light backgrounds (#f8fafc)
3. Verify dark text (#0f172a)
4. Verify borders are visible
5. Verify status colors remain vibrant

### Test Toggle
1. Click toggle button multiple times
2. Verify smooth transition
3. Verify localStorage persistence (refresh page)
4. Verify all components update

## 📝 Notes

- Theme preference is stored in localStorage as `eco-sentinel-theme`
- Default theme is `dark`
- Theme is applied via `data-theme` attribute on `<html>` element
- All status colors (red, amber, green) remain the same in both themes
- Only backgrounds, text, and borders change between themes

## ⚡ Priority for Hackathon

**High Priority:**
1. ✓ Theme toggle button (DONE)
2. ✓ Topbar theming (DONE)
3. ⏳ ForensicPanel theming (CRITICAL - most visible)
4. ⏳ Sidebar theming (IMPORTANT)

**Medium Priority:**
5. MetricCard theming
6. AlertRow theming
7. Map panel theming

**Low Priority:**
8. Hover states refinement
9. Transition animations
10. Additional theme customization

## 🎯 Current Status

**Functional:** Yes - theme toggle works, CSS variables defined
**Visual:** Partially - topbar and ticker themed, rest needs update
**Estimated Time to Complete:** 30-45 minutes for remaining components

## 🔧 Quick Fix Script

For rapid completion, use find-and-replace in VS Code:

1. Find: `border-white/\[0\.07\]`
   Replace: `style={{ border: '1px solid var(--border-primary)' }}`

2. Find: `bg-\[#05080a\]`
   Replace: `style={{ background: 'var(--bg-primary)' }}`

3. Find: `text-white/30`
   Replace: `style={{ color: 'var(--text-tertiary)' }}`

4. Find: `text-white/25`
   Replace: `style={{ color: 'var(--text-muted)' }}`

Then manually adjust for context (borderRight vs borderBottom, etc.)
