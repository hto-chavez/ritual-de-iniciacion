# Ritual de Iniciación — Primer Grado (Hermes No. 49)

App instalable (PWA) para consultar el ritual desde el celular durante la Tenida.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (puede ser público o privado si tienes plan que lo permita) y sube estos 5 archivos tal cual, sin meterlos en subcarpetas:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
2. En el repositorio: **Settings → Pages → Branch: main / (root)** → Save.
3. Espera 1-2 minutos. GitHub te dará una URL tipo `https://tuusuario.github.io/tu-repo/`.

## Instalar en Android

1. Abre esa URL en Chrome (Android).
2. Toca el menú (⋮) → **Instalar app** o **Agregar a pantalla de inicio**.
3. Queda como ícono independiente, se abre a pantalla completa y funciona sin conexión una vez cargada la primera vez.

## Actualizar contenido

Si editas `index.html` y lo vuelves a subir a GitHub, cambia el número de versión del caché en `sw.js` (`CACHE_NAME`) para que los teléfonos que ya instalaron la app descarguen la versión nueva.
