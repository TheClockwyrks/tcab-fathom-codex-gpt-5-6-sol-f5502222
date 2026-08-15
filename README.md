# Fathom

Fathom is a self-contained browser maze chase set in a bioluminescent abyss. Graze plankton while managing your glow, map corners with sonar, and use ink to evade three predators that hunt by different senses.

## Run

Requires Node.js 20 or newer.

```sh
npm ci
npm run dev
```

For the static production build:

```sh
npm run build
npm run preview
```

The production site is emitted to `dist/` and is safe to serve from any URL base path.

## Controls

- Move: arrow keys or W/A/S/D
- Sonar: Space
- Ink: Shift
- Pause: Escape or P
- Mute: M
- Menus: Up/Down and Enter or Space; Escape goes back
- Debug overlay: backtick (`)

Sonar follows corridors and sees around bends, but alerts the sound-hunting Gloamfin. Eating plankton brightens you and expands both your light and map window, but makes light-hunters notice you from farther away. Ink blinds the Lanternjaw and Flarefish, never the Gloamfin.

For automated inspection, the running game exposes the deterministic `window.__fathom` version 1 API described in `specs/instrumentation.md`.
