# Lumi Shared Components

**IMMER hier nachschauen bevor du etwas Neues baust!**

## 🪟 Modals & Dialogs

### AppModal ⭐ WICHTIGSTE KOMPONENTE

**Pfad:** `src/components/shared/AppModal.tsx`

**ALLE Modals müssen AppModal verwenden!**

```typescript
import { AppModal } from '../shared/AppModal';

// Variante 1: "selector" (default) - für Listen/Auswahl
<AppModal
  open={open}
  onClose={onClose}
  theme={theme}
  title="Musik wählen"
  icon={<MusicIcon />}
>
  {/* Scrollable content */}
</AppModal>

// Variante 2: "centered" - für Onboarding/Info/Bestätigung
<AppModal
  open={open}
  onClose={onClose}
  theme={theme}
  variant="centered"
  title="Willkommen"
  icon={<WelcomeIcon />}
  body="Beschreibungstext..."
  primaryAction={{ label: 'Los geht\'s', onClick: handleStart }}
  secondaryAction={{ label: 'Später', onClick: onClose }}
/>
```

**Props:**
- `variant`: 'selector' | 'centered'
- `title`: string
- `icon`: ReactNode
- `body`: string (nur für centered)
- `primaryAction`: { label, onClick, variant? }
- `secondaryAction`: { label, onClick, variant? }
- `maxWidth`: number (default: 400)

---

### AdminDialog

**Pfad:** `src/components/admin/shared/AdminDialog.tsx`

Modal für Admin-Bereich (nutzt intern AppModal-Patterns).

---

## 🎨 Layout Components

### PageLayout

**Pfad:** `src/components/shared/PageLayout.tsx`

Container für Hauptseiten mit Header und Gradient-Hintergrund.

---

### SubPageHeader

**Pfad:** `src/components/shared/SubPageHeader.tsx`

Navigation-Header für Unterseiten mit Back-Button.

---

## 📊 Admin Components

### AdminStatCard

**Pfad:** `src/components/admin/shared/AdminStatCard.tsx`

Statistik-Karte für Admin-Dashboard.

---

## 🧩 Widget Components

**Pfad:** `src/components/widgets/SharedWidgetComponents.tsx`

Wiederverwendbare Bausteine für Dashboard-Widgets.

---

## MUI Components (IMMER BEVORZUGEN)

Bevor du etwas baust, prüfe ob MUI es hat:

| Brauchst du... | Nutze MUI... |
|----------------|--------------|
| Button | `<Button variant="contained/outlined/text">` |
| Dialog/Modal | `<Dialog>` oder besser: `<AppModal>` |
| Text Input | `<TextField>` |
| Select/Dropdown | `<Select>` mit `<MenuItem>` |
| Checkbox | `<Checkbox>` |
| Switch/Toggle | `<Switch>` |
| Card | `<Card>` mit `<CardContent>` |
| List | `<List>` mit `<ListItem>` |
| Icons | `@mui/icons-material` |
| Tabs | `<Tabs>` mit `<Tab>` |
| Slider | `<Slider>` |
| Progress | `<CircularProgress>` / `<LinearProgress>` |
| Snackbar/Toast | `<Snackbar>` mit `<Alert>` |
| Tooltip | `<Tooltip>` |
| Menu | `<Menu>` mit `<MenuItem>` |
| Chip/Tag | `<Chip>` |
| Avatar | `<Avatar>` |
| Badge | `<Badge>` |
| Divider | `<Divider>` |

---

## Neue Component erstellen?

1. ✅ Hier nachgeschaut? MUI hat es nicht?
2. ✅ Wirklich wiederverwendbar (>2 Stellen)?
3. ✅ In `src/components/shared/` anlegen
4. ✅ **HIER DOKUMENTIEREN** nach Erstellung!
