# InterfaceVerse — ButtonVerse

ButtonVerse is a gallery of animated light and dark mode toggles. Each design has its own motion, from a sun and crescent moon to an eclipse or a pair of running characters. All the controls share one theme and switch a rotating Earth backdrop between day and night.

The gallery uses HTML, CSS, and vanilla JavaScript. It runs in a modern browser without a build step.

## Toggle collection

| Design | Animation | Shapes |
| --- | --- | --- |
| **Classic** | Sun rays and a crescent moon with sparkles | Pill and round |
| **Diagonal** | A diagonal reveal between the sun and moon | Pill and round |
| **Ocean** | A sun and moon over an animated ocean | Pill and round |
| **Cartoon** | Running sun and moon characters | Pill and round |
| **Orb** | A radiant sun and a textured moon surrounded by stars | Pill and round |
| **Eclipse** | A moon crosses the sun above drifting clouds | Pill and round |
| **Weather** | A hot sun and a shivering moon | Pill |

## Run locally

```bash
git clone https://github.com/Rudreshrudre/interfaceverse-toggle-button-animations.git
cd interfaceverse-toggle-button-animations
python3 -m http.server 4173
```

Open [http://localhost:4173](http://localhost:4173) in a modern browser.

## Controls

- **Hover with a mouse** to preview a toggle's motion.
- **Click, tap, or press Enter or Space** on a focused button to switch the entire gallery between light and dark mode.
- **Press Tab** to move between controls. Each button exposes the active theme through `aria-pressed`.
- With reduced motion enabled, the Earth backdrop seeks directly to the selected frame, and the primary toggle transitions are shortened or disabled.

## Project structure

- `index.html` contains the gallery markup, button templates, styles, event handlers, and Earth playback logic.
- `tareno-media.mp4`, `earth-day.webp`, and `earth-stars.webp` provide the Earth video, poster, and tiled star field.
- `sea-texture.webp`, `full-moon.webp`, `eclipse-clouds-loop.webp`, and `eclipse-sun.webp` provide artwork for the live toggles.
- `landscape.css`, `alpine-*.webp`, `earth-cycle.mp4`, `eclipse-clouds.webp`, and `eclipse-sun-wisps.webp` are assets from earlier background and button studies.

## More from InterfaceVerse

[Animated Back Buttons](https://github.com/Rudreshrudre/interfaceverse-back-button-animations)
