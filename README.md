# YT AutoMix 80s — Build `v5.1-45f01c`

Mixer DJ dual-deck client-side (Picture-Disc, Equal-Power Crossfade, Stanze locali/opzionali server PHP, Stampa A4, Export TXT/CSV/JSON). **Zero API Key** richiesta.

## Struttura file (fingerprint SHA-256)

```
.
├── .nojekyll
├── index.html
├── site.webmanifest
├── esempio-scaletta.txt
├── README.md
├── assets/
│   ├── app.4025dc92.css
│   ├── app.11f49c43.js
│   ├── favicon.9f98e994.svg
│   ├── vinyl-grooves.b4981c2b.svg
│   ├── icon-192.19c12118.png
│   ├── apple-touch-icon.c104bfba.png
│   └── og-image.a9a49109.jpg
└── api/                         (opzionale: solo per hosting PHP come InfinityFree)
    ├── .htaccess
    ├── config.php
    ├── stanze.php
    └── rooms/
        ├── .htaccess
        └── index.php
```

## Deploy

* **GitHub Pages:** carica tutti i file nella root del repository (`assets/`, `index.html`, `site.webmanifest`, `.nojekyll`). La cartella `api/` non viene eseguita su GitHub Pages e può essere omessa.
* **InfinityFree / Hosting PHP (`tombola90.free.nf`):** estrai tutto lo ZIP in `htdocs/`, verifica i permessi di scrittura su `api/rooms/` e imposta `allowed_hosts` / `pin_hash` opzionale in `api/config.php`.
* **Test locale:** evita `file://` (YouTube può restituire Error 153). Avvia `python3 -m http.server 8080` e apri `http://localhost:8080`.

## Scorciatoie tastiera

* `Spazio` — Play / Pausa (deck attivo)
* `N` — Crossfade al brano successivo
* `M` — Mute / Unmute deck attivo
* `Esc` — Chiude la modale aperta
