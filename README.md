# Fieldwork Studio

An endless, drag-anywhere portfolio site. Tiles sit in columns that wrap in every direction; you drag, fling, scroll or use the arrow keys to move around, and the field bends and splits its colours as it picks up speed.

**Live site:** https://aquib9911.github.io/fieldwork-studio/

The whole site is one file, [`index.html`](index.html). There is no build step.

## What it does

- **Endless field.** Seven columns of tiles (two of them wide) repeat seamlessly on both axes.
- **Motion with momentum.** Drag and fling, mouse wheel or trackpad, or hold the arrow keys. When nobody touches it, the field drifts slowly.
- **Speed effects.** Moving fast bends the screen edges (barrel distortion), splits the colours and zooms out slightly. All of it is done in a WebGL shader with three.js.
- **Intro.** Tiles reveal outward from the centre, the logo mark's four pieces fly in, then the name wipes in.
- **Top bar.** Services, Work and Contact glide the field to that part of the grid. Work steps through the projects one by one. The logo mark opens like an aperture when you move fast or hover it.
- **Bottom bar.** Live local clock, X/Y position readout, and the controls hint.
- **Tiles you can open.** A label follows the cursor over projects, services and contact. Clicking glides the tile to the centre and opens a popup card. The contact card has a Copy address button.
- **Keyboard.** Arrow keys to move, Enter opens the tile under the centre crosshair, Esc closes the popup.
- **Sound (off by default).** A whoosh that follows your speed, plus soft clicks, all generated in the browser.
- **Fallbacks.** Without WebGL or JavaScript, the same content shows as a plain readable page. Motion effects are switched off for people who ask their system for reduced motion.

## Run it on your computer

You need any simple local web server, because the browser blocks some features when a page is opened straight from disk.

With Python (already installed on macOS):

```bash
git clone https://github.com/aquib9911/fieldwork-studio.git
cd fieldwork-studio
python3 -m http.server 5173
```

Then open http://localhost:5173 in your browser.

With Node.js instead:

```bash
npx serve .
```

## Change the content

Open `index.html` and look near the top of the `<script>` block.

| What you want to change | Where |
| --- | --- |
| Brand name, hero lines, about text, quote | `CONTENT` (`C = { ... }`) |
| Services and their lists | `C.services` |
| Projects (title, year, roles, description, image) | `C.projects` |
| Contact email and popup text | `C.email`, `C.contactHead`, `C.contactBody`, `C.contactFine` |
| Project images | `C.imageUrl` (any image URL that allows cross-origin use) |
| Which tiles appear in which column | `COLUMNS` |
| Feel of the motion (momentum, drift, bend, colour split) | `CONFIG` |
| Colours | `:root` in the `<style>` block and `COL` in the script |

Project images are placeholders from [picsum.photos](https://picsum.photos). To use your own, put the image files in the repository (for example `images/harbour.jpg`) and change `C.imageUrl` to return that path.

## Publish changes

The site is served by GitHub Pages straight from the `main` branch, so every push to `main` goes live.

```bash
git add .
git commit -m "Update content"
git push
```

Wait about a minute, then reload the live link. You can also edit `index.html` in the GitHub website and commit there.

If the site ever stops updating, check **Settings → Pages**: *Source* should be *Deploy from a branch*, with `main` and `/ (root)` selected.

## Built with

- [three.js](https://threejs.org) r128 for the WebGL tile field
- [GSAP](https://gsap.com) 3.12 for flights, reveals and the popup
- Fonts from Google Fonts: Space Grotesk, Space Mono and Fraunces
- Placeholder photos from picsum.photos

Layout and motion are inspired by [reframehk.com](https://reframehk.com). The code, brand and copy here are original placeholders.
