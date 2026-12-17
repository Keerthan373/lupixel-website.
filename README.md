# Lupixel — technology with understanding

A responsive, single-page brand website built with HTML, CSS and JavaScript. The design pairs an editorial, warm-paper layout with a lightweight Three.js hero scene and subtle scroll-driven motion.

## Run locally

Open `index.html` or serve the repository root with any static file server. The 3D hero loads Three.js from jsDelivr and requires network access plus WebGL. If the library or WebGL is unavailable, the CSS illustration remains visible.

## Deploy

Import this GitHub repository into a static hosting provider such as Vercel. Use the **Other** framework preset and serve the repository root; there is no build step.

## Visual identity

The original palette is built around a warm, human editorial base and a vivid digital accent:
- Warm porcelain: `#f6f2e9`; soft paper: `#eee8dd`; clean surface: `#fffdf8`
- Deep aubergine ink: `#211a31`; raised dark: `#302545`
- Electric violet: `#6248e8`; deeper violet: `#5038cf`
- Acid lime: `#d6f36a`; soft lilac: `#ded8ff`; warm coral: `#ff7963`

The palette is intentionally not a generic black-and-neon AI aesthetic. Porcelain and aubergine provide a grounded editorial base; violet signals invention; lime and coral provide small, purposeful moments of energy.

## Motion and performance

- A real-time Three.js hero: faceted violet glass core, lime and coral orbital rings, satellite nodes and soft lighting.
- Pointer position and page scroll subtly influence the 3D object.
- Scroll reveals run once when content enters the viewport.
- Project artwork responds to pointer tilt on fine-pointer devices.
- The renderer pauses when the hero is off-screen or the document is hidden.
- Pixel ratio is capped at 1.25 and the render loop is limited to roughly 30 fps.
- Reduced-motion preferences disable animated motion and keep the CSS fallback visible.

## Content

The site presents four directions: young minds, small businesses, technology access and original products. Portfolio statuses are explicit. Product directions are not presented as launched products; project artwork is illustrative, not screenshots. No unverified customer metrics, testimonials or outcomes are claimed.

## Design record

See [the redesign record](docs/design/lupixel-redesign.md).
