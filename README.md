# Fitness – persoonlijk trainingsdashboard

Web-app (PWA) voor 3 krachttrainingen, 4-weken programma, conditietraining en historiek.
Gegevens worden lokaal op het toestel bewaard (localStorage).

## Bestanden
- `index.html` – de app
- `manifest.json` – app-naam, kleuren en iconen
- `sw.js` – service worker (offline werken + updates)
- `icons/` – app-iconen

## Update uitvoeren
1. Vervang `index.html` door de nieuwe versie.
2. Verhoog in `sw.js` de `CACHE_NAME` (bv. `fitness-v1` → `fitness-v2`).
3. Commit. Na 1–2 minuten staat de update online; sluit de app op de iPhone volledig en open opnieuw.
