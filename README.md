# ⛳ Golf Caddie PWA

Din smarta golfpartner - nu som installierbar Progressive Web App!

## 🎯 Funktioner

### ✅ Installerbara funktioner
- **Fungerar offline** - Använd appen även utan internetuppkoppling
- **Verklig GPS-positionering** - Exakt avståndsmätning till flagga
- **Live väderdata** - OpenWeatherMap integration
- **Intelligent klubbval** - Baserat på vind, temperatur och avstånd
- **Sikteråd** - Kompensation för sidovind
- **13 klubbor** - Anpassa dina egna klubbor
- **18 hål** - Komplett golfbana
- **Sparar dina inställningar** - LocalStorage för klubbor, hål och preferenser

### 📱 PWA-funktioner
- ✅ Installeras som app på hemskärmen
- ✅ Fullskärmsläge
- ✅ Offline-funktionalitet
- ✅ Automatisk cachning
- ✅ Uppdateras automatiskt
- ✅ Snabb och responsiv

## 📦 Installation

### Alternativ 1: Öppna direkt i webbläsaren (Enklast!)

1. Ladda upp alla filer till en webbserver eller använd GitHub Pages
2. Öppna `index.html` i din mobil-webbläsare
3. En installations-prompt kommer att dyka upp
4. Klicka på "Installera" - klart!

### Alternativ 2: Lokal testning

```bash
# Använd Python för lokal server
python3 -m http.server 8000

# Eller använd Node.js
npx http-server -p 8000

# Öppna sedan: http://localhost:8000
```

### Alternativ 3: GitHub Pages (Gratis hosting!)

1. Skapa ett nytt GitHub repository
2. Ladda upp alla filer
3. Gå till Settings → Pages
4. Välj "main" branch
5. Din app är nu live på: `https://dittnamn.github.io/golf-caddie`

## 📱 Installera på telefon

### iPhone/iPad (Safari)
1. Öppna appen i Safari
2. Tryck på delningsknappen (↗️)
3. Välj "Lägg till på hemskärm"
4. Tryck "Lägg till"

### Android (Chrome)
1. Öppna appen i Chrome
2. En banner dyker upp: "Lägg till Golf Caddie på startsidan"
3. Tryck "Lägg till"
4. Alternativt: Meny (⋮) → "Lägg till på startsidan"

## 🗂️ Filstruktur

```
golf-caddie/
├── index.html          # Huvudfil med all funktionalitet
├── manifest.json       # PWA-konfiguration
├── sw.js              # Service Worker (offline-funktionalitet)
├── create-icons.html  # Generera app-ikoner
└── README.md          # Den här filen
```

## 🔧 Anpassning

### Ändra API-nyckel
I `index.html`, hitta raden:
```javascript
const API_KEY = '99d688898682ba4fc727529cd0fbd7ac';
```
Byt ut mot din egen OpenWeatherMap API-nyckel.

### Ändra standarddata
- **Klubbor**: Redigera `clubs` state i koden
- **Hål**: Redigera `holes` state med dina GPS-koordinater
- **Färger**: Ändra Tailwind-klasser i HTML

### Skapa ikoner
1. Öppna `create-icons.html` i en webbläsare
2. Två PNG-filer laddas ner automatiskt
3. Spara som `icon-192.png` och `icon-512.png`

## 🌐 Väder-API

Appen använder OpenWeatherMap för väderdata:
- Gratis upp till 1000 anrop/dag
- Skaffa API-nyckel på: https://openweathermap.org/api
- Uppdateras automatiskt varje 10:e minut

## 🔒 Privacy & Data

- All data sparas lokalt i din webbläsare (LocalStorage)
- Ingen data skickas till externa servrar (förutom OpenWeatherMap)
- GPS-position används endast för avståndsmätning
- Fungerar helt offline efter första installation

## 🐛 Felsökning

### Appen installeras inte
- Kontrollera att du använder HTTPS (eller localhost)
- Försök i Chrome/Safari
- Rensa webbläsarens cache

### GPS fungerar inte
- Tillåt platsåtkomst i webbläsaren
- Kontrollera att GPS är aktiverat på telefonen
- Prova utomhus för bättre signal

### Väder uppdateras inte
- Kontrollera internetuppkoppling
- Verifiera API-nyckeln
- Kolla att du inte överskridit API-gränsen

### Offline-läge fungerar inte
- Öppna appen minst en gång online först
- Service Worker måste installeras
- Kontrollera i Developer Tools → Application → Service Workers

## 📊 Browser Support

- ✅ Chrome/Edge (Android & Desktop)
- ✅ Safari (iOS & macOS)
- ✅ Firefox (Android & Desktop)
- ✅ Samsung Internet
- ⚠️ Opera (begränsad support)

## 🚀 Framtida förbättringar

Idéer för vidareutveckling:
- [ ] Scorekort med slagräkning
- [ ] Statistik över rundor
- [ ] Flera sparade banor
- [ ] Delning av bandata
- [ ] Putt-linje hjälp
- [ ] Höjdskillnads kompensation
- [ ] Social features (jämför med vänner)

## 💡 Tips

1. **Aktivera auto-uppdatering** för väder - slipper manuella uppdateringar
2. **Kalibrera klubbor** - lägg in dina faktiska slaglängder
3. **Registrera GPS-koordinater** - använd Google Maps för att hitta exakta flaggpositioner
4. **Offline först** - Installera och ladda appen före du åker till golfbanan

## 📝 Licens

Fri att använda och modifiera för personligt bruk.

## 🤝 Bidra

Hittat en bugg eller vill lägga till en funktion?
1. Forka repot
2. Skapa en branch
3. Skicka en Pull Request

## ⛳ Lycka till på banan!

Använd appen väl och må dina putts rulla rakt! 🏌️‍♂️
