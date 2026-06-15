# 💀 Calavera – Digitaler Punkteblock

Digitaler Punkteblock für das Würfelspiel **Calavera** von Klaus-Jürgen Wrede (moses. Verlag).

## 🚀 GitHub Pages Deployment

### Option A — Automatisch (empfohlen)
1. Repository auf GitHub erstellen
2. Alle Dateien hochladen (`git push`)
3. **Settings → Pages → Source: GitHub Actions** wählen
4. Der Workflow deployt automatisch bei jedem Push

### Option B — Manuell
1. **Settings → Pages → Source: Deploy from a branch**
2. Branch: `main`, Ordner: `/ (root)`
3. Speichern → App unter `https://USERNAME.github.io/REPO/`

## 📱 Als App installieren

| Platform | Anleitung |
|----------|-----------|
| **iOS Safari** | Teilen-Button → „Zum Home-Bildschirm" |
| **Android Chrome** | Menü (⋮) → „App installieren" |
| **Desktop Chrome** | Adressleiste → Install-Icon |

## ✨ Features

- 📊 Originalgetreuer Calavera-Zählblock (13 Zellen, korrekte Zonen)
- ✕ Direkt Kreuze antippen
- ❄️ Einfrieren mit automatischer Punkteberechnung
- 💰 Bonuspunkte werden automatisch vergeben
- ✅ Rundenbasierter Ablauf mit Bestätigung
- 🏁 Spielende-Erkennung nach Regelwerk
- 📄 Anleitung offline verfügbar
- 💾 Spielstand wird lokal gespeichert

## 📁 Dateistruktur

```
calavera-app/
├── index.html          ← Haupt-App
├── manifest.json       ← PWA-Manifest
├── sw.js               ← Service Worker (Offline)
├── anleitung.pdf       ← Spielanleitung
├── icons/              ← App-Icons (alle Grössen)
│   ├── icon-*.png
│   ├── icon.svg
│   └── splash-*.png    ← iOS Splash Screens
└── .github/
    └── workflows/
        └── deploy.yml  ← Auto-Deploy

```

## ⚖️ Lizenz

App-Code: MIT  
Spielinhalt & Regelwerk: © 2019 moses. Verlag GmbH, Klaus-Jürgen Wrede
