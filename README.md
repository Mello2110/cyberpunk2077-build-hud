# CP2077 // v2.51 Modular Build HUD

Eigenständige **Single-File-Web-App (`index.html`)** zum Planen, Speichern und Teilen von **Cyberpunk 2077 (Patch 2.5 / 2.51 & Phantom Liberty)** Builds — komplett ohne Backend, Datenbank oder Accounts.

## Features
- **Vollständige Patch-2.51-Datenbank (352 Einträge):**
  - **5 Attribute** (INT, TECH, REF, BODY, COOL) inkl. Live-Fortschrittsbalken & Budget-Berechnung (`BASE // LV.50` & `PL // LV.60`)
  - **173 Perks** mit automatischer Voraussetzungs-Prüfung (`req`) & Kaskaden-Verwaltung
  - **99 Cyberware-Implantate** über alle 10 Körperslots inkl. Live-Kapazitätsbalken (`CAPACITY` / `FURY ZONE` / `OVERLOAD`)
  - **17 Quickhacks**, **51 Waffen** (Smart, Power, Tech, Melee) und **7 Relic-Skill-Tree-Knoten**
- **Kontextsensitive rechte Spalte:** *Quickhack Queue* wird automatisch nur bei ausgerüstetem Cyberdeck angezeigt; bei Sandevistan, Berserk oder Chrome Compressor erscheint stattdessen die *OS-Telemetrie-Karte*.
- **Ohne Account & Datenbank nutzbar:**
  - **Auto-Save & Auto-Draft** im `localStorage` (inkl. Verwalten & Löschen eigener Builds)
  - **URL-Hash-Sharing (`#b=...`):** Komplettes Build direkt im Link teilbar
  - **JSON Import / Export + KI-Agent Export-Prompt:** Ein Klick kopiert das exakte JSON-Schema samt aller 352 gültigen IDs, damit KI-Agents geplante Builds direkt importierbar ausgeben können

## Nutzung & Hosting
- **Lokal:** Einfach `index.html` per Doppelklick im Browser öffnen.
- **Static Hosting (GitHub Pages / Vercel / Netlify):** Repository verbinden und Root-Verzeichnis (`/`) ohne Build-Schritt ausliefern.
