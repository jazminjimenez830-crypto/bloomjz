# BLOOM — sitio web

Esta carpeta contiene la página web estática de BLOOM, preparada para publicarse con **GitHub Pages**.

## Archivos
- `index.html`: página principal.
- `.nojekyll`: evita el procesamiento Jekyll de GitHub Pages.

## Publicar en GitHub Pages
1. Entra a GitHub y crea un repositorio nuevo (por ejemplo, `bloom-web`).
2. Sube **el contenido de esta carpeta** al nivel principal del repositorio: `index.html`, `.nojekyll` y `README.md`.
3. Abre **Settings → Pages**.
4. En **Build and deployment**, selecciona `Deploy from a branch`.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio. La dirección aparecerá en esa misma sección.

## Importante
- La página utiliza Tailwind CSS, Google Fonts, Material Symbols e imágenes alojadas en servidores externos. Para que se vean correctamente, el sitio necesita conexión a internet y esos recursos externos deben seguir disponibles.
- Los botones de preventa/compra y el formulario de suscripción son elementos visuales del diseño original; todavía no están conectados a una pasarela de pago, base de datos ni servicio de correo.
- Los textos de certificaciones, garantías, testimonios, precios y disponibilidad se conservaron tal como venían en el archivo recibido. Verifica que sean reales y estén autorizados antes de publicar comercialmente.
