# Webqualizer

Parametric EQ web app built with the Web Audio API.

## Para Recruiters / Hiring Managers

- Proyecto frontend tecnico orientado a audio en tiempo real con UX interactiva.
- Evidencia de implementacion: DSP aplicado en navegador, visualizacion dinamica y control fino por banda.
- Enfoque de ingenieria: rendimiento perceptual, configuracion exportable y flujo reproducible.
- Stack: JavaScript, Web Audio API, Canvas/SVG, HTML, CSS.

Contacto directo: WhatsApp [+52 443 722 0983](https://wa.me/524437220983)  
Portfolio: https://www.vmdev.lat  
GitHub: https://github.com/Tiggreee

## Features
- Local file load via input and drag/drop
- Stream URL playback via `<audio>`
- 6 parametric bands with per-band bypass
- Global bypass and master volume
- Realtime EQ response graph with draggable nodes
- Presets + JSON import/export
- Pre/Post spectrum analyzer
- A/B slots with optional approximate loudness matching

## Local run
Serve this folder with any static server:

```bash
py -m http.server 5500
```

Then open http://localhost:5500

## Deploy to GitHub Pages
1. Push repository to GitHub.
2. In GitHub: Settings -> Pages -> Build and deployment -> Source: `Deploy from a branch`.
3. Select branch `main` and folder `/ (root)`.
4. Save and wait 1-2 minutes for publishing.
