W PWA 2.0 — instalación sin PC ni servidor propio

CONTENIDO
- index.html: aplicación principal.
- manifest.webmanifest: nombre, iconos e instalación PWA.
- sw.js: caché para abrir la agenda sin conexión después de la primera carga.
- icon-192.png / icon-512.png: iconos de instalación.

PUBLICAR GRATIS DESDE EL CELULAR (GitHub Pages)
1. Iniciá sesión o creá una cuenta en GitHub.
2. Creá un repositorio nuevo llamado w-agenda. Para usar GitHub Pages gratis, el repositorio debe ser público; eso hace público el CÓDIGO, no los datos que cargues dentro de la app.
3. En el repositorio, elegí Add file > Upload files y extraé el ZIP y subí los seis archivos de la app (index.html, manifest.webmanifest, sw.js, icon.svg, icon-192.png e icon-512.png). El README.txt es opcional; no subas la carpeta contenedora.
4. Entrá a Settings > Pages. En Build and deployment elegí Deploy from a branch, branch main y carpeta /(root); guardá.
5. Esperá a que GitHub publique la dirección https://TU-USUARIO.github.io/w-agenda/
6. Abrí esa dirección en Chrome en tu Samsung. Menú ⋮ > Instalar aplicación o Añadir a pantalla de inicio.

PRIVACIDAD Y LÍMITES
- Las tareas, notas, metas, hábitos y diario se guardan en el almacenamiento local del navegador del dispositivo. No se suben al repositorio.
- No borres los datos del sitio ni uses modo incógnito si querés conservarlos. Exportá una copia desde Ajustes.
- La app y la agenda funcionan sin conexión después de la primera carga; el clima necesita internet.
- La bienvenida por voz puede ser bloqueada al abrir por las políticas de Chrome. Si pasa, tocá Probar bienvenida una vez.
- Alfred, SAM y TARS son perfiles locales con estilos distintos. Las voces disponibles dependen de las voces instaladas en Android.
- La IA local no es un modelo generativo como ChatGPT. La conexión generativa de Firebase/Gemini de la APK no se puede trasladar de forma segura a una web estática sin configurar un proyecto y una arquitectura de acceso segura. No publiques claves API en el repositorio.

ACTUALIZAR
Cuando haya una versión nueva, reemplazá estos archivos en el repositorio. El service worker usa una versión de caché; si el navegador no actualiza enseguida, cerrá W y volvé a abrirla con conexión.
