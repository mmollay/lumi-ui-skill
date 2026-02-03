# Anti-Patterns (NIEMALS MACHEN)

## ❌ Modal Anti-Patterns

### Eigenes Modal bauen
```typescript
// ❌ FALSCH - Eigenes Modal
<Modal open={open}>
  <Box sx={{ ... eigene Styles ... }}>
    {content}
  </Box>
</Modal>

// ✅ RICHTIG - AppModal nutzen
<AppModal open={open} onClose={onClose} theme={theme} title="Titel">
  {content}
</AppModal>
```

### Dialog statt AppModal
```typescript
// ❌ FALSCH - MUI Dialog direkt
<Dialog open={open}>
  <DialogTitle>Titel</DialogTitle>
  <DialogContent>...</DialogContent>
</Dialog>

// ✅ RICHTIG - AppModal (hat bereits Glassmorphism, Dark Mode, etc.)
<AppModal open={open} onClose={onClose} theme={theme} title="Titel">
  ...
</AppModal>
```

---

## ❌ Styling Anti-Patterns

### Hardcoded Colors
```typescript
// ❌ FALSCH
sx={{ color: '#7B68EE', backgroundColor: 'white' }}

// ✅ RICHTIG
const glassColors = getGlassColors(isDarkMode, theme);
sx={{ color: theme.colors.primary, backgroundColor: glassColors.glassBg }}
```

### Hardcoded Spacing (px)
```typescript
// ❌ FALSCH
sx={{ padding: '16px', margin: '8px', gap: '12px' }}

// ✅ RICHTIG
sx={{ padding: 2, margin: 1, gap: 1.5 }}  // MUI spacing units
// oder
sx={{ padding: theme.spacing(2) }}
```

### Hardcoded Border Radius
```typescript
// ❌ FALSCH
sx={{ borderRadius: '16px' }}

// ✅ RICHTIG
import { BORDER_RADIUS } from '../../styles/sharedStyles';
sx={{ borderRadius: BORDER_RADIUS.md }}
```

### Inline Styles statt sharedStyles
```typescript
// ❌ FALSCH - Duplizierter Glassmorphism Code
sx={{
  backgroundColor: 'rgba(255,255,255,0.7)',
  backdropFilter: 'blur(20px)',
  border: '1px solid rgba(255,255,255,0.5)',
}}

// ✅ RICHTIG - getGlassColors nutzen
const glassColors = getGlassColors(isDarkMode, theme);
sx={{
  backgroundColor: glassColors.glassBg,
  backdropFilter: 'blur(20px)',
  border: `1px solid ${glassColors.glassBorder}`,
}}
```

---

## ❌ Component Anti-Patterns

### Component ohne Check ob existiert
```typescript
// ❌ FALSCH - Neuen Button-Typ bauen ohne nachzuschauen
const CustomPrimaryButton = () => { ... }

// ✅ RICHTIG - MUI Button mit Lumi-Styling
<Button 
  variant="contained" 
  sx={{ 
    backgroundColor: theme.colors.primary,
    borderRadius: BORDER_RADIUS.md 
  }}
>
```

### Duplizierte Logik
```typescript
// ❌ FALSCH - Dark Mode Check überall kopieren
const isDark = window.matchMedia('(prefers-color-scheme: dark)').matches;

// ✅ RICHTIG - Hook nutzen
import { useDarkMode } from '../../utils/advancedSettings';
const isDarkMode = useDarkMode();
```

### Theme nicht durchreichen
```typescript
// ❌ FALSCH - theme prop vergessen
<ChildComponent />

// ✅ RICHTIG - theme immer durchreichen
<ChildComponent theme={theme} />
```

---

## ❌ Struktur Anti-Patterns

### Component am falschen Ort
```typescript
// ❌ FALSCH - Shared component in feature-Ordner
src/components/meditation/ReusableCard.tsx

// ✅ RICHTIG - Shared components in shared/
src/components/shared/ReusableCard.tsx
```

### Keine Dokumentation
```typescript
// ❌ FALSCH - Component ohne JSDoc
export const MyComponent = () => { ... }

// ✅ RICHTIG - Mit Dokumentation
/**
 * MyComponent - Beschreibung was es tut
 * 
 * @example
 * <MyComponent prop1="value" />
 */
export const MyComponent = () => { ... }
```

---

## Checkliste vor Commit

- [ ] Keine hardcoded Colors?
- [ ] Keine hardcoded px-Werte?
- [ ] AppModal statt eigenes Modal?
- [ ] getGlassColors für Glassmorphism?
- [ ] useDarkMode Hook statt eigener Check?
- [ ] Theme prop durchgereicht?
- [ ] Shared Component dokumentiert?
