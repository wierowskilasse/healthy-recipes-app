# Healthy Recipes App 🥗

Eine schöne, moderne Web-App für gesunde Rezepte mit Einkaufslisten-Funktion.

## ✨ Features

- 📖 **Rezepte anzeigen** — Übersichtliche Karten mit Bild, Nährwerten und Zubereitungszeit
- ➕ **Rezepte hinzufügen** — Eigene Rezepte mit Foto, Zutaten und Zubereitung
- 📷 **Fotos hochladen** — Direkt im Browser Bilder hinzufügen (Base64, kein Server nötig)
- 🔥 **Kalorien & Nährwerte** — Pro Portion: kcal, Protein, Kohlenhydrate, Fett
- 🛒 **Einkaufsliste** — Zutaten aus Rezepten mit einem Klick hinzufügen
- 🔍 **Suche & Filter** — Nach Name, Zutaten oder Kategorie filtern
- 💾 **LocalStorage** — Alle Daten bleiben im Browser gespeichert

## 🚀 Live Demo

**GitHub Pages:** `https://[username].github.io/healthy-recipes-app/`

## 🛠️ Technologien

- **HTML5** — Semantische Struktur
- **CSS3** — Modernes Design mit CSS Grid & Flexbox
- **JavaScript (Vanilla)** — Keine Frameworks, pure JS
- **LocalStorage API** — Client-seitige Datenspeicherung
- **FileReader API** — Bild-Upload im Browser

## 📱 Screenshots

Die App ist vollständig responsive und funktioniert auf Desktop, Tablet und Smartphone.

### Desktop-Ansicht
- Grid-Layout mit Rezeptkarten
- Detail-Ansicht in Modal
- Sidebar-Navigation

### Mobile-Ansicht
- Stacked Layout
- Touch-optimierte Buttons
- Bottom Navigation

## 🎯 Verwendung

### Rezept hinzufügen
1. Klicke auf "➕ Rezept hinzufügen"
2. Fülle Name, Kategorie und Zubereitungszeit aus
3. Gib Nährwerte ein (optional)
4. Liste Zutaten auf (eine pro Zeile)
5. Beschreibe die Zubereitung
6. Lade ein Foto hoch (optional)
7. Speichern!

### Einkaufsliste erstellen
1. Öffne ein Rezept (Klick auf Karte)
2. Wähle "🛒 Zur Einkaufsliste hinzufügen"
3. Alle Zutaten werden übernommen
4. In der Einkaufsliste kannst du:
   - Abhaken was du hast
   - Einzelne Zutaten löschen
   - Liste drucken
   - Alles löschen

### Suche & Filter
- **Suche:** Tippe in die Suchleiste (Name oder Zutat)
- **Filter:** Klicke auf Tags (Frühstück, Mittagessen, Vegan, etc.)

## 🗂️ Daten

Die App startet mit 3 Beispiel-Rezepten:
1. Quinoa-Bowl mit Avocado
2. Overnight Oats mit Beeren
3. Gegrillter Lachs mit Spargel

Alle Daten werden im Browser-LocalStorage gespeichert und bleiben auch nach dem Schließen erhalten.

## 🎨 Design-Features

- 🌿 **Grünes Farbschema** — Passt zum gesunden Thema
- ✨ **Sanfte Animationen** — Hover-Effekte und Übergänge
- 🎯 **Modernes UI** — Cards, Shadows, Rounded Corners
- ♿ **Barrierefrei** — ARIA-Labels, Keyboard-Navigation
- 🖨️ **Print-Styles** — Einkaufsliste optimal zum Ausdrucken

## 🔧 Entwicklung

### Lokale Entwicklung
```bash
# Einfach die index.html im Browser öffnen
open index.html

# Oder mit Live-Server
npx live-server
```

### Daten zurücksetzen
Im Browser-Console:
```javascript
localStorage.clear();
location.reload();
```

## 📄 Lizenz

MIT License — Feel free to use and modify!

## 🙏 Credits

Erstellt mit ❤️ von Frank (Project Manager) & Team
- Frontend Agent — HTML/CSS/JS
- GitHub Integration — Runner Agent

---

**Live-Version:** [Hier klicken](https://[username].github.io/healthy-recipes-app/)
