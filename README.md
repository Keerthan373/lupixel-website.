# Lupixel — cinematic 3D brand experience

A responsive static website using HTML, CSS and JavaScript. The hero loads a lightweight Three.js scene from jsDelivr, with CSS fallback art if WebGL or the CDN is unavailable.

## Run locally

Open `index.html` or serve the repository root with any static file server. The 3D hero requires WebGL and network access to load Three.js.

## Deploy to Vercel

1. Import this GitHub repository into Vercel.
2. Choose **Other** as the framework preset.
3. Leave the build command and output directory empty.
4. Deploy. Vercel serves `index.html` from the repository root.

## Brand and colour

The site uses the `night-amber` palette documented in [Charles' 3D explainer toolkit](https://github.com/LemonFace0309/charles-skills/tree/main/skills/editing/charles-3d-explainers):
- Night navy: `#0d1626`, `#04060b`, `#0a1322`
- Raised structure: `#111a28`, `#122132`, `#152539`, `#1b2a44`
- Warm key light / action: `#ffb43c`; warm core: `#eed5b1`
- Cool secondary / rim: `#5aa8ff`, `#6fa8ff`
- Atmospheric haze: `#7f8fb2`

The hero is a low-poly metallic core with amber and blue orbital rings, satellite nodes and two contrasting light sources. Pointer and scroll position influence the 3D orientation. Sections reveal as they enter view; project and pillar surfaces use restrained perspective tilt. The renderer caps pixel ratio and pauses while off-screen. Reduced-motion preferences disable scroll reveals and the animated 3D scene.

## Content

Four directions: young minds, small businesses, technology access and original products. Portfolio statuses are explicit; no customers, testimonials, metrics or outcomes are invented. Project artwork is illustrative, not screenshots.

## Design references

The named palette and 3D lighting direction come from Charles' `night-amber` look in [charles-3d-explainers](https://github.com/LemonFace0309/charles-skills/tree/main/skills/editing/charles-3d-explainers). Layout, colour, motion and polish guidance is informed by the same skills repository. The implementation is original.

See [the design record](docs/design/lupixel-redesign.md).
