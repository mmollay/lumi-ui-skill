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
