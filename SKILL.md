---
name: lumi-ui-system
description: |
  Enforce MUI + Lumi Design System consistency for LumiApp development.
  MUST be used BEFORE any UI work. Checks existing components first.
  Never create new modals, buttons, cards or forms without checking
  references/components.md. Triggers on: UI, design, component, modal,
  button, form, styling, MUI, Material Design, LumiApp, Lumi, theme,
  glassmorphism, frosted glass.
---

# Lumi UI System (MUI + Glassmorphism)

## 🚨 MANDATORY BEFORE ANY UI WORK

1. **READ** `{baseDir}/references/components.md` — was existiert schon?
2. **READ** `{baseDir}/references/design-tokens.md` — welche Tokens nutzen?
3. **CHECK** `{baseDir}/references/patterns.md` — gibt's ein Pattern dafür?
4. **ONLY IF NOTHING EXISTS** → neuen Component bauen UND dokumentieren

## Quick Reference

### Core Design Principles

- **Glassmorphism** mit Backdrop Blur
- **WCAG 2.1 AA** konforme Kontraste
- **6 Farbthemen** (Purple, Ocean, Forest, Sunset, Sakura, Midnight)
- **Dark/Light Mode** Support via `useDarkMode()` Hook

### Component Hierarchy

```
AppModal          → ALLE Modals (selector + centered variant)
PageLayout        → Seiten-Container mit Header
SubPageHeader     → Unterseiten-Navigation
SharedWidgetComponents → Widget-Bausteine
```

### Before Creating ANY Component

- [ ] `references/components.md` gelesen?
- [ ] MUI Component verfügbar? → Nutzen!
- [ ] Shared Component existiert? → Nutzen!
- [ ] Design Tokens aus `references/design-tokens.md` verwendet?
- [ ] Nach Erstellung zu `references/components.md` hinzugefügt?

## Anti-Patterns (NIEMALS)

See `{baseDir}/references/anti-patterns.md` for full list.

**Quick Don'ts:**
- ❌ Eigenes Modal bauen statt AppModal
- ❌ Hardcoded Colors statt Theme
- ❌ Inline Styles statt sharedStyles
- ❌ Neuer Component ohne Check ob existiert
- ❌ px-Werte statt MUI Spacing (theme.spacing())
