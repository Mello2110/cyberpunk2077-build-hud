---
id: "cyberpunk2077-build-hud"
title: "CP2077 Modular Build HUD"
icon: "icon-512.png"
tagline: "Standalone single-file Cyberpunk 2077 (Patch 2.51) build planner with URL sharing and AI-agent JSON export."
category: "tool"
status: "production"
featured: false
badge: "Open Source"
problemStatement: "Planning late-game Cyberpunk 2077 builds across Patch 2.51 and Phantom Liberty requires tracking attribute caps, cascading perk prerequisites, cyberware capacity limits, and operating-system synergies simultaneously. Existing web planners often rely on heavy accounts, bloated UIs, or outdated patch tables that make rapid iteration and AI-assisted build sharing cumbersome."
technicalSolution: "Implemented as a zero-dependency single-file HTML5 application containing an embedded 352-entry Patch 2.51 dataset (attributes, perks, cyberware, quickhacks, weapons, and Relic nodes) with instant EN/DE localization inside a non-scrolling 3-column tactical HUD. Client-side state auto-drafts and persists in localStorage, exports/imports .json backup files, serializes complete builds into URL-safe Base64 hashes (#b=...), and provides a one-click bilingual AI-agent prompt containing all valid entity IDs."
techStack:
  - "HTML5"
  - "CSS3"
  - "Vanilla JavaScript"
  - "LocalStorage API"
  - "SVG"
architectureHighlights:
  - "Zero-build single-file architecture bundling 352 Patch 2.51 game entities, EN/DE localization, CSS Grid HUD, and state engine in index.html"
  - "Recursive perk prerequisite validation (req) and live cyberware capacity metering with Fury Zone and Overload states"
  - "Context-sensitive right panel switching automatically between Quickhack Queue (Cyberdeck) and OS Telemetry (Sandevistan/Berserk/Chrome Compressor)"
  - "Auto-draft localStorage persistence, .json file backup/restore, stateless Base64 URL-hash sharing (#b=...), and a bilingual AI-agent prompt generator"
screenshots:
  - "/screenshots/cyberpunk2077-build-hud/01-overview.png"
  - "/screenshots/cyberpunk2077-build-hud/02-feature.png"
  - "/screenshots/cyberpunk2077-build-hud/03-detail.png"
links:
  chromeWebStore: ""
  demoUrl: "https://mello2110.github.io/cyberpunk2077-build-hud/"
  githubUrl: "https://github.com/Mello2110/cyberpunk2077-build-hud"
sandbox:
  enabled: true
  type: "remote"
  embedUrl: "https://mello2110.github.io/cyberpunk2077-build-hud/"
  notes: "Interactive Patch 2.51 Cyberpunk 2077 Build HUD hosted on GitHub Pages."
stats:
  version: "v1.0.0"
---

# CP2077 Modular Build HUD

[![Status](https://img.shields.io/badge/Status-Active-emerald?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](#)

> Standalone single-file Cyberpunk 2077 (Patch 2.51) build planner with URL sharing and AI-agent JSON export.

<p align="left">
  <a href="https://mello2110.github.io/cyberpunk2077-build-hud/"><b>Live Demo / Web App</b></a> &nbsp;|&nbsp;
  <a href="https://github.com/Mello2110/cyberpunk2077-build-hud"><b>GitHub Repository</b></a> &nbsp;|&nbsp;
  <a href="https://github.com/Mello2110"><b>Mellow Solutions on GitHub</b></a> &nbsp;|&nbsp;
  <a href="https://buymeacoffee.com/mellowsolutions"><b>Buy Me a Coffee</b></a>
</p>

---

## Problem & Motivation
Planning endgame builds for **Cyberpunk 2077 (Patch 2.5 / 2.51 & Phantom Liberty)** involves juggling strict attribute budgets (`BASE // LV.50` vs. `PL // LV.60`), cascading perk dependencies, cyberware capacity thresholds (`CAPACITY`, `FURY ZONE`, `OVERLOAD`), operating-system mechanics, and Relic upgrades. Many browser-based calculators require accounts, suffer from slow multi-page navigation, or lack clean import/export workflows for iterating on builds with AI assistants.

## Technical Solution
**CP2077 Modular Build HUD** solves this as a completely self-contained, zero-dependency single-file web application (`index.html`). All 352 Patch 2.51 game entries — 5 attributes, 173 perks, 99 cyberware implants across 10 body slots, 17 quickhacks, 51 weapons, and 7 Relic Skill Tree nodes — are bundled locally and rendered inside a fixed 3-row, 3-column tactical viewport HUD with a live hover inspector footer.

### Key Capabilities
- **Bilingual EN / DE Interface:** Defaults to English with an instant `EN | DE` switcher covering the entire HUD, all 352 database descriptions, and the AI-agent export prompt.
- **Context-Sensitive OS Panel:** Displays the *Quickhack Queue* automatically when a Cyberdeck is equipped, or switches to the *OS Telemetry Card* for Sandevistan, Berserk, and Chrome Compressor loadouts.
- **Zero-Backend Persistence, `.json` Backups & Sharing:** Automatic `localStorage` auto-draft and saved-build management (including delete), `.json` file save/load backups, plus stateless URL-hash sharing (`#b=...`) using UTF-8-safe Base64 encoding.
- **JSON Import/Export & AI-Agent Prompt:** One-click copy of the exact JSON schema and all 352 valid entity IDs so LLMs and AI agents can generate directly importable builds without hallucinated IDs.

## Preview
![Main 3-Column Tactical HUD](docs/screenshots/cyberpunk2077-build-hud-01-overview.png)
![Cyberware Catalog Modal](docs/screenshots/cyberpunk2077-build-hud-02-feature.png)
![JSON Import/Export & AI-Agent Prompt Modal](docs/screenshots/cyberpunk2077-build-hud-03-detail.png)

## Architecture & Tech Stack
- **Languages & Frameworks:** Pure HTML5, CSS3 (CSS Grid, custom properties, clip-path HUD geometry), and Vanilla ES6+ JavaScript — zero frameworks, zero bundlers, zero external runtime dependencies.
- **Core Architecture:**
  - **Embedded Dataset & Lookup Maps:** 352 structured Patch 2.51 entities indexed via `Map` lookups (`attr`, `perk`, `cw`, `qh`, `wpn`, `relic`) for O(1) validation and live inspector rendering.
  - **State & Sanitization Engine:** Centralized `currentBuild` state with `sanitizeBuild()` clamping levels, Street Cred, attribute points, perk prerequisites (`req`), and gear tiers (`T1`–`5++`).
  - **Persistence & Serialization:** Namespaced `localStorage` keys for saved builds, active selection, and auto-drafts, complemented by URL-safe Base64 hash serialization (`encodeHash` / `decodeHash`).
  - **UI & Branding:** Fixed `50px | 1fr | 112px` viewport layout with inline tactical SVG icons, searchable catalog drawers with DLC (`BASE` / `PL`) filters, and integrated Mellow Solutions footer branding.

## Installation & Usage
1. **Live Web App (GitHub Pages):**
   - Open directly in your browser: [https://mello2110.github.io/cyberpunk2077-build-hud/](https://mello2110.github.io/cyberpunk2077-build-hud/)
2. **Local Execution (Zero Setup):**
   - Clone or download the repository and open `index.html` directly in any modern browser.
3. **Static Hosting:**
   - Hosted via GitHub Pages (`main` branch, `/ (root)` folder) — zero build step or package installation required.
4. **Controls:**
   - **Left-Click:** Increment rank/tier (`+1`) or toggle selection.
   - **Right-Click:** Decrement rank/tier (`-1`).
   - **Shift + Click:** Set perk/item directly to maximum rank.
   - **Header Actions:** Use `SAVE`, `LINK`, `JSON`, or `RESET` to manage, share, or export builds.

## License & Disclaimer
Part of the **Mellow Solutions** portfolio. Provided under the MIT License as-is for non-commercial and personal utility. Cyberpunk 2077 is a trademark of CD PROJEKT S.A.; this is an unofficial community planning utility.
