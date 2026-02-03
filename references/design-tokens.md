# Lumi Design Tokens

Zentrale Design-Konstanten für konsistentes UI. **IMMER diese Tokens verwenden!**

## Spacing Scale (MUI Units)

```typescript
// 1 unit = 8px - Verwende theme.spacing(x)
xs: 0.5   // 4px  - Minimal
sm: 1     // 8px  - Small
md: 1.5   // 12px - Medium
lg: 2     // 16px - Large
xl: 3     // 24px - Extra Large
xxl: 4    // 32px - Double XL
```

**Beispiel:** `sx={{ padding: theme.spacing(2) }}` statt `padding: '16px'`

## Border Radius

```typescript
sm: '12px'   // Inputs, outline buttons
md: '16px'   // Standard buttons, cards, chips
lg: '20px'   // Selection cards
xl: '24px'   // Main panels
round: '50%' // Icons, avatars
```

## Status Colors (Tailwind-inspiriert)

```typescript
SUCCESS: '#22c55e'  // green-500
WARNING: '#f59e0b'  // amber-500
ERROR: '#ef4444'    // red-500
```

## Glass Colors (Dark/Light Mode)

```typescript
// Text auf frosted glass (WCAG 2.1 AA konform)
textOnCard:          isDark ? '#ffffff' : '#1a1a1a'
textOnCardSecondary: isDark ? 'rgba(255,255,255,0.8)' : '#444444'
textOnCardMuted:     isDark ? 'rgba(255,255,255,0.6)' : '#666666'

// Frosted Glass Oberflächen
glassBg:       isDark ? 'rgba(20,25,35,0.65)' : 'rgba(255,255,255,0.72)'
glassBgHover:  isDark ? 'rgba(25,30,42,0.75)' : 'rgba(255,255,255,0.82)'
glassBorder:   isDark ? 'rgba(255,255,255,0.15)' : 'rgba(255,255,255,0.6)'
```

**Nutzung:**
```typescript
import { getGlassColors } from '../../styles/sharedStyles';
const glassColors = getGlassColors(isDarkMode, theme);
```

## Color Themes (6 verfügbar)

| ID | Name | Primary | Secondary |
|----|------|---------|-----------|
| purple | Mystic Purple | #7B68EE | #FF6B9D |
| ocean | Ocean Blue | #4A90E2 | #50E3C2 |
| forest | Forest Green | #66BB6A | #FFA726 |
| sunset | Sunset Orange | #FF7043 | #FFCA28 |
| sakura | Sakura Pink | #F48FB1 | #CE93D8 |
| midnight | Midnight Dark | #5C6BC0 | #7986CB |

**Zugriff:** `theme.colors.primary`, `theme.gradient`, `theme.glowColor`

## Import Pfade

```typescript
import { SPACING_SCALE, BORDER_RADIUS, STATUS_COLORS, getGlassColors } from '../../styles/sharedStyles';
import { colorThemes, type ColorTheme } from '../../themes/colorThemes';
import { useDarkMode } from '../../utils/advancedSettings';
```
