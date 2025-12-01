
# AIRSTAGE – Berlin Loft Landingpage (GitHub Pages Version, Thomas Rasinski)

Dieses Paket enthält eine statische Landingpage für **AIRSTAGE – Immobilien-Drohnenaufnahmen & FPV-Reels in Berlin** von **Thomas Rasinski**.

## Dateien

- `index.html` – die Landingpage mit angepassten Texten, Leistungen und Preisen
- `styles.css` – Styling im dunklen, urbanen „Berlin Loft“-Look
- `hero-placeholder.jpg` – Platzhalter-Hintergrundbild für den Hero (kannst du durch ein eigenes Bild ersetzen)

## Preise / Einordnung

Die enthaltenen Paketpreise sind grob an typische Berliner Marktpreise angelehnt und leicht darunter positioniert (z. B. einfache Fotopakete ab ca. 179 € aufwärts).  
Passe die Preise gern an deine Erfahrung, deinen Aufwand und deine Zielkunden an.

## GitHub Pages Nutzung (Kurz)

1. Neues Repository anlegen (z. B. `airstage-landing` oder `DEINUSERNAME.github.io`).
2. Inhalt dieses ZIPs hochladen (`index.html`, `styles.css`, `hero-placeholder.jpg`, `README.md`).
3. In den Repository-Settings unter **Pages**:  
   - Source: „Deploy from branch“  
   - Branch: `main` / `master`, Folder: `/ (root)`  
4. Speichern – nach kurzer Zeit ist die Seite online.

## Logo einbinden

Im Header steht aktuell nur der Text **AIRSTAGE**.  
Wenn du ein Logo-Bild hast, lege es einfach als Datei (z. B. `airstage-logo.png`) in den Ordner und ersetze im `<div class="logo">` in `index.html` den Kommentar durch ein `<img>`:

```html
<div class="logo">
  <img src="airstage-logo.png" alt="AIRSTAGE Logo">
</div>
```

## Kontaktformular

Das Formular ist nur ein visueller Platzhalter.  
Für echte Anfragen kannst du z. B. den Button in eine `mailto:`-Adresse oder zu einem externen Formular verlinken.
