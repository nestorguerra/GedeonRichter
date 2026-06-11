# Encuentros de Dirección · Gedeon Richter

App web mobile-first para los asistentes al **Encuentro de Dirección con Gedeon Richter** — 11 de junio de 2026, IE Tower planta 24 (Madrid). Estética Liquid Glass, agenda en vivo con la sesión en curso resaltada, ponentes, sede con mapa e información práctica. Instalable como PWA y funcional offline.

## Contenido del repositorio

| Archivo | Función |
|---|---|
| `index.html` | La aplicación completa (HTML + CSS + JS en un solo archivo) |
| `manifest.webmanifest` | Manifest PWA (nombre, iconos, colores, modo standalone) |
| `sw.js` | Service worker: cachea la app para uso offline |
| `icon-192.png`, `icon-512.png` | Iconos PWA |
| `apple-touch-icon.png` | Icono al añadir a pantalla de inicio en iOS |
| `.nojekyll` | Desactiva el procesado Jekyll de GitHub Pages |

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `encuentros-gedeon-richter`).
2. Sube **todos** los archivos de este ZIP a la raíz del repositorio:
   ```bash
   git clone https://github.com/TU_USUARIO/encuentros-gedeon-richter.git
   cd encuentros-gedeon-richter
   # copia aquí los archivos del ZIP
   git add .
   git commit -m "App del Encuentro de Dirección Gedeon Richter"
   git push
   ```
   (O simplemente arrastra los archivos en la web de GitHub: *Add file → Upload files*.)
3. En el repositorio: **Settings → Pages → Build and deployment**
   - Source: `Deploy from a branch`
   - Branch: `main` / carpeta `/ (root)` → **Save**
4. En uno o dos minutos la app estará en:
   `https://TU_USUARIO.github.io/encuentros-gedeon-richter/`

## Notas

- **Rutas relativas**: todo usa rutas relativas, así que funciona igual en la raíz del dominio o en un subdirectorio de Pages.
- **PWA**: en móvil, "Añadir a pantalla de inicio" la instala como app a pantalla completa. El service worker la deja operativa sin conexión (el mapa embebido sí requiere red).
- **Sesión en curso**: el resaltado "En curso" / "A continuación" se calcula con la hora del dispositivo y solo se activa el 11 de junio de 2026. Se refresca cada minuto.
- **Actualizaciones**: si cambias contenido después de publicar, sube los cambios y, en `sw.js`, incrementa la versión del caché (`encuentros-gr-v1` → `v2`) para que los visitantes reciban la nueva versión.
- **Contenido a verificar**: los textos de la pestaña Info (wifi, dress code, acceso) son orientativos; ajústalos a la logística real antes del evento.
