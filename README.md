# Vietnam Crossing

**[Play Vietnam Crossing](https://annatimopheeva.github.io/vietnam-crossing/)**

![Vietnam Crossing gameplay](preview.png)

Crossing the street in Vietnam is a skill in its own right. Now it's a browser game.

Navigate five increasingly busy streets, dodge scooters, cars and buses, and collect Vietnamese coffee, coconuts and bánh mì along the way.

Beyond the traffic, everyday life goes on: a street food vendor, a sleeping cat, fishermen on the water and a child flying a kite.

**Inside:** 5 streets · progressive difficulty · animated coastal scenery · collectible street food · a safe zone at the centre of the road.

**Controls:** WASD or arrow keys. Best experienced on desktop.

## Credits

- Concept, art direction, visual design, asset refinement, game design and testing — **Anya Timofeeva**, graphic & communication designer · [Telegram](https://t.me/annatimopheeva)
- AI-assisted illustration and coding — developed with ChatGPT under my direction

Plain HTML, CSS and JavaScript with Canvas. No frameworks.

**Status:** Playtest build · v107


## Project structure

- `index.html` — page markup and ordered script entry points.
- `css/style.css` — interface styles.
- `js/assets.js` — image paths and loading.
- `js/state.js` — canvas setup and shared game state.
- `js/sprites.js` — sprite drawing helpers.
- `js/gameplay.js` — controls, traffic, scoring and collisions.
- `js/renderer.js` — scenery, effects and rendering.
- `js/main.js` — game loop and diagnostics.
- `assets/` — original image files organized by role.

The JavaScript files are classic scripts loaded in dependency order; no build step or framework is required. Serve the repository root with a static HTTP server (for example, `python3 -m http.server 8000`) or use GitHub Pages.
