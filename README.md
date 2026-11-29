# Calendario de Adviento para Rosario ♡

Una página estática hecha con HTML, CSS y JavaScript. Está preparada para publicarse gratis con GitHub Pages.

## Archivos
- `index.html`: estructura de la página.
- `styles.css`: diseño minimalista y adaptable a celular.
- `script.js`: calendario, sorpresas, desbloqueo por fecha y progreso.
- `assets/fotos/`: carpeta para tus fotografías.

## Antes de publicarlo
1. Abre `script.js`.
2. Busca el arreglo `surprises`. Cada objeto corresponde a un día del 1 al 25.
3. Cambia los textos de ejemplo por sus recuerdos reales.
4. Para agregar una foto, copia el archivo a `assets/fotos/` y escribe su ruta en `photo`, por ejemplo:
   `photo: "assets/fotos/nuestro-dia.jpg"`
5. Para agregar una canción, pega un enlace en `songUrl`, por ejemplo:
   `songUrl: "https://open.spotify.com/track/..."`

**Importante:** deja `photo: ""` o `songUrl: ""` si ese día no tendrá foto o canción. Usa nombres de archivo simples, sin espacios ni tildes.

## Cómo funciona el desbloqueo
El calendario está configurado para diciembre de 2026: cada día se habilita en su fecha local. Fuera de diciembre de 2026, los días permanecen bloqueados hasta que el año 2027 haya comenzado; después del 31 de diciembre de 2026 se habilitan todos.

El progreso de las sorpresas abiertas se guarda en el navegador de cada dispositivo mediante `localStorage`. No se sincroniza entre celulares ni navegadores.

## Publicar en GitHub Pages
1. Entra a GitHub y crea un repositorio nuevo, por ejemplo `calendario-rosario`.
2. Sube `index.html`, `styles.css`, `script.js` y la carpeta `assets`.
3. En el repositorio entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Elige la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio. La dirección será parecida a:
   `https://TU-USUARIO.github.io/calendario-rosario/`

## Nota de privacidad
El sitio publicado en GitHub Pages será accesible para cualquiera que tenga el enlace (y posiblemente descubrible públicamente según la configuración del repositorio). No subas información íntima ni fotos que Rosario no quiera compartir. El contenido del sitio no está protegido por contraseña.
