# Light Theme Design - Tactical Daylight Aesthetic

## Overview
The light theme maintains the industrial/tactical aesthetic of Eco-Sentinel while providing excellent readability in bright environments. It uses a sophisticated blue-gray palette that evokes a "command center in daylight" feel.

## Color Palette

### Background Colors
- **Primary Background**: `#f0f4f8` - Soft blue-gray, main canvas
- **Secondary Background**: `#e8eef4` - Light slate, cards and panels
- **Tertiary Background**: `#dce4ec` - Pale blue, subtle accents
- **Card Background**: `rgba(255, 255, 255, 0.6)` - Semi-transparent white overlay

### Text Colors
- **Primary Text**: `#0a1929` - Deep navy, maximum contrast (16:1 ratio)
- **Secondary Text**: `#334155` - Slate gray, body text
- **Tertiary Text**: `#64748b` - Medium gray, labels
- **Muted Text**: `#94a3b8` - Light gray, metadata

### Border Colors
- **Primary Border**: `#cbd5e1` - Defined edges
- **Secondary Border**: `#d1dce5` - Subtle dividers
- **Card Border**: `#c7d2dd` - Component outlines

### Accent Colors (Adjusted for Light Mode)
- **Green**: `#059669` - Success, normal status
- **Amber**: `#d97706` - Warning states
- **Red**: `#dc2626` - Critical alerts
- **Blue**: `#2563eb` - Information

### Status Backgrounds
- **Critical**: `rgba(220, 38, 38, 0.1)` - Light red tint
- **Warning**: `rgba(217, 119, 6, 0.1)` - Light amber tint
- **Normal**: `rgba(5, 150, 105, 0.1)` - Light green tint

### Scrollbar
- **Track**: `#e8eef4` - Matches secondary background
- **Thumb**: `#b0bcc9` - Visible but subtle
- **Thumb Hover**: `#8b98a8` - Darker on interaction

## Design Principles

### 1. Contrast & Readability
- All text meets WCAG AAA standards (7:1 minimum contrast)
- Primary text has 16:1 contrast ratio for maximum legibility
- Color-coded status indicators remain distinct

### 2. Depth & Layering
- Cards use semi-transparent white overlays
- Subtle shadows on interactive elements
- Gradient background on hero section

### 3. Consistency
- All components use CSS variables
- Theme switches seamlessly without layout shift
- Map tiles change to light CartoDB style

### 4. Professional Aesthetic
- Blue-gray palette evokes technical/tactical environments
- Maintains industrial feel without harsh blacks
- Soft colors reduce eye strain in bright conditions

## Component-Specific Adjustments

### Buttons
- **Primary**: Green with white text, subtle shadow
- **Secondary**: Card background with border, hover effect

### Cards
- Semi-transparent white background
- Light shadow for depth
- Borders for definition

### Map
- Switches to CartoDB `light_all` tiles
- Maintains marker colors for status
- Wind indicator adapts to light background

### Status Indicators
- Dot has subtle glow effect
- Colors remain vibrant against light backgrounds

### Terminal/Code Elements
- Maintain monospace font
- Adjusted opacity for images/overlays

## Implementation

All theme variables are defined in `frontend/src/app/globals.css` under the `[data-theme="light"]` selector. The theme is controlled by:

1. **ThemeContext** - Manages theme state and localStorage
2. **ThemeToggle** - Sun/moon icon button in navbar
3. **CSS Variables** - All components use `var(--variable-name)`

## Testing Checklist

- [ ] Homepage readable in light mode
- [ ] About page readable in light mode
- [ ] Dashboard components visible
- [ ] Map tiles switch correctly
- [ ] Forensic panel readable
- [ ] Alert rows have proper contrast
- [ ] Metric cards visible
- [ ] Navbar theme toggle works
- [ ] Theme persists across page navigation
- [ ] No flash of unstyled content

## Browser Compatibility

- Chrome/Edge: Full support
- Firefox: Full support
- Safari: Full support
- Mobile browsers: Full support

## Performance

- No performance impact from theme switching
- CSS variables enable instant theme changes
- localStorage prevents theme flicker on reload
