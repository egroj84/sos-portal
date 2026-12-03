# SOS Portal · Manual de recuperación

App web para iPhone (y cualquier móvil) que explica, paso a paso, cómo devolver a la normalidad el **Portal de Seguridad** y sus aplicaciones: Parte diario, Pertenencias, Objetos perdidos, Revisión de pulsadores y Llavero.

- Lo primero que pregunta es **dónde está instalado el Portal de Seguridad**: a partir de ahí, cada guía dice las carpetas exactas (y las carpetas de datos de cada aplicación, si se indican).
- **¿Qué está pasando?**: dos o tres preguntas y te lleva a la guía que toca.
- Más de 40 guías ilustradas con dibujos de las pantallas, los avisos y las carpetas.
- Buscador, filtro por aplicación y pasos que se marcan al ir haciéndolos.
- Funciona **sin conexión** una vez abierta.
- El teléfono del Inspector se guarda **solo en el móvil** de cada uno (botón ⚙︎ arriba a la derecha), igual que las rutas de la instalación.
- No contiene contraseñas ni datos: se puede publicar.

## Publicarla en GitHub Pages

1. En GitHub, crea un repositorio nuevo (por ejemplo `sos-portal`). Puede ser público.
2. Sube **todo el contenido** de esta carpeta: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll` y la carpeta `icons`. Desde la web: **Add file ▸ Upload files** y arrastra los archivos.
3. Ve a **Settings ▸ Pages**. En **Build and deployment**, elige **Deploy from a branch**, la rama **main** y la carpeta **/ (root)**. Pulsa **Save**.
4. En uno o dos minutos sale la dirección: `https://TU-USUARIO.github.io/sos-portal/`.

## Ponerla en el iPhone

1. Abre la dirección en **Safari**.
2. Botón **Compartir** ▸ **Añadir a pantalla de inicio**.
3. Se abre como una app, con su icono, y funciona aunque no haya cobertura.

## Cambiar o añadir guías

Todo el contenido está al principio del `<script>` de `index.html`:

- `APPS`: las aplicaciones y cómo se llaman sus archivos.
- `GUIAS`: cada guía (título, cuándo usarla, quién puede hacerlo, pasos y avisos).
- `DIAG`: las preguntas de «¿Qué está pasando?».

Después de cambiar algo, sube el `index.html` nuevo y cambia `VERSION` en `sw.js` (por ejemplo `sos-portal-v2`), para que los móviles se actualicen.
