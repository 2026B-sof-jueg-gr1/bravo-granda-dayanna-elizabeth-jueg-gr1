# La Travesía de la Pelotita

Una pelotita de goma sin nombre ha perdido el camino de vuelta a casa y debe rodar por ocho paisajes del mundo para reencontrarse con sus amigos. Juego de plataformas en 2D hecho con Phaser 3, con arte dibujado por código.

- Landing: https://2026b-sof-jueg-gr1.github.io/bravo-granda-dayanna-elizabeth-jueg-gr1/
- Juego: https://2026b-sof-jueg-gr1.github.io/bravo-granda-dayanna-elizabeth-jueg-gr1/mi-primer-juego/
- itch.io: https://dayita593.itch.io/a-travesia-de-la-pelotita-daya-bravo

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `index.html` | Landing page (sin Phaser): descripción, controles, clasificación y créditos. |
| `mi-primer-juego/` | Juego: `index.html` carga Phaser y `game.js` contiene toda la lógica. |
| `docs/narrativa.md` | Narrativa oficial: logline, paisajes, avatares, atuendos y resonancia ludonarrativa. |
| `.github/workflows/deploy-itchio.yml` | Workflow que publica `mi-primer-juego/` en itch.io con Butler. |
| `README.md` | Este documento. |

## Correr en local con Live Server

1. Abre la carpeta del repositorio en Visual Studio Code.
2. Instala la extensión **Live Server** (de Ritwick Dey).
3. Haz clic derecho sobre `index.html` (landing) o `mi-primer-juego/index.html` (juego) y elige **Open with Live Server**.
4. Se abrirá el navegador en `http://127.0.0.1:5500/`. Para el juego, entra a `mi-primer-juego/`.

Los controles están en la landing y en el juego: flechas para moverse, Espacio o ↑ para saltar, Shift para correr, C para cambiar de pelota y Esc para el menú.

## Publicar en itch.io

El workflow `Publicar en itch.io` sube `mi-primer-juego/` a itch.io con cada push a `main`, o de forma manual desde la pestaña **Actions**.

1. **Crear la página del juego** en itch.io: entra a tu panel de creador, elige *Create new project*, tipo *HTML*, y marca la opción de juego para navegador.
2. **Generar la API key:** en itch.io ve a *Settings > API keys* y crea una nueva clave.
3. **Guardar el secret** en GitHub: *Settings > Secrets and variables > Actions > New repository secret*, con el nombre `BUTLER_API_KEY` y la clave como valor.
4. **Guardar las variables** en el mismo panel, pestaña *Variables*:
   - `ITCH_USER`: tu usuario de itch.io.
   - `ITCH_GAME`: la parte final de la URL de tu página del juego en itch.io.
5. Corre el workflow desde **Actions > Publicar en itch.io > Run workflow**, o haz un push a `main`.

## Créditos

- **Diseño, programación y arte:** Dayanna Elizabeth Bravo Granda.
- **Motor:** Phaser 3, licencia MIT.
- **Herramientas:** Visual Studio Code, GitHub Pages y Butler de itch.io.
- Trabajo individual para la asignatura ISWD823, 2026.
