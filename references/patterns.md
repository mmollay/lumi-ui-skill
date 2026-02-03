# UI Patterns (Kopiervorlagen)

## Modal Pattern

### Info/Willkommen Modal
```typescript
<AppModal
  open={showWelcome}
  onClose={() => setShowWelcome(false)}
  theme={theme}
  variant="centered"
  title="Willkommen bei Lumi"
  icon={<AutoAwesomeIcon sx={{ fontSize: 48 }} />}
  body="Deine Reise zur inneren Ruhe beginnt hier. Entdecke geführte Meditationen, Atemübungen und vieles mehr."
  primaryAction={{
    label: 'Jetzt starten',
    onClick: handleStart,
  }}
  secondaryAction={{
    label: 'Später',
    onClick: () => setShowWelcome(false),
  }}
/>
```

### Auswahl/Selector Modal
```typescript
<AppModal
  open={showSelector}
  onClose={() => setShowSelector(false)}
  theme={theme}
  title="Musik auswählen"
  icon={<MusicNoteIcon />}
>
  <List>
    {items.map(item => (
      <ListItem 
        key={item.id}
        onClick={() => handleSelect(item)}
        sx={{
          borderRadius: BORDER_RADIUS.md,
          '&:hover': { backgroundColor: glassColors.glassBgHover },
        }}
      >
        {item.name}
      </ListItem>
    ))}
  </List>
</AppModal>
```

### Bestätigungs-Modal
```typescript
<AppModal
  open={showConfirm}
  onClose={() => setShowConfirm(false)}
  theme={theme}
  variant="centered"
  title="Session beenden?"
  icon={<WarningIcon sx={{ color: STATUS_COLORS.WARNING }} />}
  body="Dein Fortschritt wird nicht gespeichert."
  primaryAction={{
    label: 'Beenden',
    onClick: handleEnd,
    variant: 'primary',
  }}
  secondaryAction={{
    label: 'Weitermachen',
    onClick: () => setShowConfirm(false),
  }}
/>
```

---

## Card Pattern

### Glassmorphism Card
```typescript
const glassColors = getGlassColors(isDarkMode, theme);

<Box
  sx={{
    backgroundColor: glassColors.glassBg,
    backdropFilter: 'blur(20px)',
    border: `1px solid ${glassColors.glassBorder}`,
    borderRadius: BORDER_RADIUS.lg,
    padding: 2,
    boxShadow: glassColors.glassShadow,
  }}
>
  <Typography sx={{ color: glassColors.textOnCard }}>
    Card Content
  </Typography>
</Box>
```

### Selectable Card
```typescript
<Box
  onClick={() => setSelected(item.id)}
  sx={{
    backgroundColor: selected === item.id 
      ? glassColors.glassBgSelected 
      : glassColors.glassBg,
    backdropFilter: 'blur(20px)',
    border: `2px solid ${selected === item.id 
      ? theme.colors.primary 
      : glassColors.glassBorder}`,
    borderRadius: BORDER_RADIUS.lg,
    padding: 2,
    cursor: 'pointer',
    transition: 'all 0.2s ease',
    '&:hover': {
      backgroundColor: glassColors.glassBgHover,
    },
  }}
>
  {item.name}
</Box>
```

---

## Button Pattern

### Primary Button
```typescript
<Button
  variant="contained"
  onClick={handleClick}
  sx={{
    backgroundColor: theme.colors.primary,
    borderRadius: BORDER_RADIUS.md,
    textTransform: 'none',
    fontWeight: 600,
    '&:hover': {
      backgroundColor: theme.colors.primaryDark,
    },
  }}
>
  Button Text
</Button>
```

### Secondary/Outline Button
```typescript
<Button
  variant="outlined"
  onClick={handleClick}
  sx={{
    borderColor: glassColors.glassBorder,
    color: glassColors.textOnCard,
    borderRadius: BORDER_RADIUS.md,
    textTransform: 'none',
    '&:hover': {
      backgroundColor: glassColors.glassBgHover,
      borderColor: theme.colors.primary,
    },
  }}
>
  Button Text
</Button>
```

---

## Form Pattern

### Text Input
```typescript
<TextField
  fullWidth
  label="Name"
  value={value}
  onChange={(e) => setValue(e.target.value)}
  sx={{
    '& .MuiOutlinedInput-root': {
      borderRadius: BORDER_RADIUS.sm,
      backgroundColor: glassColors.glassBg,
      '& fieldset': {
        borderColor: glassColors.glassBorder,
      },
      '&:hover fieldset': {
        borderColor: theme.colors.primary,
      },
    },
    '& .MuiInputLabel-root': {
      color: glassColors.textOnCardSecondary,
    },
  }}
/>
```

---

## List Pattern

### Basic List Item
```typescript
<Box
  sx={{
    display: 'flex',
    alignItems: 'center',
    gap: 1.5,
    p: 1.5,
    borderRadius: BORDER_RADIUS.md,
    backgroundColor: glassColors.glassBg,
    border: `1px solid ${glassColors.glassBorder}`,
    cursor: 'pointer',
    transition: 'all 0.2s ease',
    '&:hover': {
      backgroundColor: glassColors.glassBgHover,
    },
  }}
  onClick={() => handleSelect(item)}
>
  {/* Icon */}
  <Box
    sx={{
      width: 40,
      height: 40,
      borderRadius: BORDER_RADIUS.sm,
      display: 'flex',
      alignItems: 'center',
      justifyContent: 'center',
      background: `linear-gradient(135deg, ${theme.colors.primary} 0%, ${theme.colors.secondary} 100%)`,
    }}
  >
    <ItemIcon sx={{ color: '#fff' }} />
  </Box>
  
  {/* Text */}
  <Box sx={{ flex: 1 }}>
    <Typography sx={{ fontWeight: 600, color: glassColors.textOnCard }}>
      {item.name}
    </Typography>
    <Typography sx={{ fontSize: '0.85rem', color: glassColors.textOnCardSecondary }}>
      {item.description}
    </Typography>
  </Box>
</Box>
```

---

## Icon Badge Pattern

### Gradient Icon Badge (Small - 36x36)
```typescript
<Box
  sx={{
    width: 36,
    height: 36,
    borderRadius: BORDER_RADIUS.sm,
    background: `linear-gradient(135deg, ${theme.colors.primary} 0%, ${theme.colors.secondary} 100%)`,
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    boxShadow: `0 4px 12px ${alpha(theme.colors.primary, 0.3)}`,
  }}
>
  <IconComponent sx={{ color: '#fff', fontSize: 20 }} />
</Box>
```

### Large Icon Badge (80x80 - für Modals)
```typescript
<Box
  sx={{
    width: 80,
    height: 80,
    borderRadius: '50%', // BORDER_RADIUS.round
    background: `linear-gradient(135deg, ${theme.colors.primary} 0%, ${theme.colors.secondary} 100%)`,
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    mx: 'auto',
    mb: 3,
    boxShadow: `0 8px 32px ${alpha(theme.colors.primary, 0.4)}`,
  }}
>
  <IconComponent sx={{ color: '#fff', fontSize: 40 }} />
</Box>
```

---

## Hooks Pattern

### Standard Component Setup
```typescript
import { useDarkMode } from '../../utils/advancedSettings';
import { getGlassColors, BORDER_RADIUS, STATUS_COLORS } from '../../styles/sharedStyles';
import type { ColorTheme } from '../../themes/colorThemes';

interface MyComponentProps {
  theme: ColorTheme;
  // ... andere props
}

export const MyComponent: React.FC<MyComponentProps> = ({ theme, ...props }) => {
  const isDarkMode = useDarkMode();
  const glassColors = getGlassColors(isDarkMode, theme);

  return (
    // ... component
  );
};
```
