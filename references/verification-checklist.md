# Verification Checklist

**Nach jedem UI-Task diese Checkliste durchgehen!**

## 📋 Component Creation

- [ ] **Existenz geprüft?** → `components.md` gelesen?
- [ ] **MUI verfügbar?** → MUI Component statt custom nutzen
- [ ] **Shared Component?** → Nicht duplizieren, wiederverwenden!

## 🎨 Styling

- [ ] **Keine hardcoded Colors?** → `theme.colors.*` oder `getGlassColors()`
- [ ] **Keine hardcoded px-Werte?** → `theme.spacing()` nutzen
- [ ] **Border Radius aus Tokens?** → `BORDER_RADIUS.md/lg/xl`
- [ ] **Glassmorphism korrekt?** → `getGlassColors(isDarkMode, theme)`

## 🪟 Modals

- [ ] **AppModal genutzt?** → NICHT MUI Dialog oder eigenes Modal
- [ ] **Korrekte Variante?** → `selector` für Listen, `centered` für Onboarding
- [ ] **Icon übergeben?** → `icon={<IconComponent />}`
- [ ] **Theme prop?** → `theme={theme}` übergeben

## 🌓 Dark Mode

- [ ] **useDarkMode Hook?** → Nicht eigener Dark Mode Check
- [ ] **In beiden Modi getestet?** → Dark + Light Mode visuell prüfen
- [ ] **Text-Kontraste OK?** → WCAG 2.1 AA konform (via `glassColors.textOnCard`)

## 📱 Responsive

- [ ] **Mobile getestet?** → Viewport <400px
- [ ] **Tablet getestet?** → Viewport 768px
- [ ] **Desktop getestet?** → Viewport >1200px

## 📝 Dokumentation

- [ ] **JSDoc Kommentar?** → Beschreibung + @example
- [ ] **components.md aktualisiert?** → Neuen Component dokumentiert
- [ ] **Pattern dokumentiert?** → Falls wiederverwendbar → `patterns.md`

## 🧪 Testing

- [ ] **Visuell getestet?** → UI sieht aus wie erwartet
- [ ] **Interaktion getestet?** → Buttons, Inputs, Modals funktionieren
- [ ] **Fehlerfall getestet?** → Was passiert bei Fehler?

## 🚀 Pre-Commit

- [ ] **Alle Checklisten-Punkte erfüllt?**
- [ ] **Commit Message klar?** → `feat(ui): add xyz modal`
- [ ] **Changelog aktualisiert?** → Falls breaking change

---

## 🎯 Quick Self-Review Questions

1. **Würde ein anderer Developer verstehen was dieser Component tut?**
2. **Ist der Code konsistent mit dem Rest der App?**
3. **Habe ich etwas dupliziert das schon existiert?**
4. **Funktioniert es in Dark Mode genauso gut wie in Light Mode?**
5. **Sieht es aus wie der Rest der Lumi App?** (Glassmorphism, Gradients, Border Radius)

---

**Bei Unsicherheit:** → `references/anti-patterns.md` lesen!
