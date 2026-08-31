# Biotransformación SAS — Control de Producción V1.23 Web

Versión preparada para publicación en GitHub Pages.

## Característica principal

La aplicación conserva IndexedDB como almacenamiento local. Cada dispositivo/navegador mantiene una base de datos independiente; los datos NO se sincronizan entre equipos.

## Publicar en GitHub Pages

1. Crear un repositorio en GitHub.
2. Subir todos los archivos de esta carpeta a la raíz del repositorio.
3. Ir a **Settings → Pages**.
4. En **Build and deployment**, elegir **Deploy from a branch**.
5. Seleccionar la rama `main` y carpeta `/ (root)`.
6. Guardar y esperar a que GitHub Pages publique el sitio.

La aplicación quedará disponible en una dirección similar a:
`https://USUARIO.github.io/NOMBRE-REPOSITORIO/`

## Importante sobre los datos

IndexedDB pertenece al navegador/dispositivo. Si se usa otro navegador o se borran los datos del sitio, se puede perder la base local. Utilice el módulo de respaldo de la aplicación periódicamente.

## Archivos

- `index.html`: aplicación principal.
- `manifest.webmanifest`: configuración instalable como aplicación web.
- `sw.js`: caché para mejorar disponibilidad con conectividad intermitente.
- `.nojekyll`: evita procesamiento innecesario de GitHub Pages.
