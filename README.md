# Fábrica de Apps (sin PC)

Plantilla para hacer apps solo desde el celular. Claude escribe el código y lo sube aquí; GitHub compila en la nube.

| Qué | Dónde queda |
|---|---|
| App web (PWA) | GitHub Pages — se instala desde Safari/Chrome con "Agregar a inicio" |
| Android | Releases → `android-latest` → descargar el `.apk` |
| iPhone | TestFlight (necesita los secrets de Apple, ver `ios.yml`) |

- El código de la app va en `app/`.
- Nombre e ID de la app: `capacitor.config.json`.
- Cada cambio en `main` vuelve a compilar todo solo. También se puede lanzar a mano en la pestaña **Actions**.
- Para una app nueva: usar este repo como plantilla ("Use this template").
