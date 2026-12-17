# Lupixel website — full visual redesign

## Direction

**Make technology make sense.** The website is built around a warmer, more human, more recognisable identity. It should feel like a thoughtful technology studio rather than a generic dark AI startup template.

## Original palette

- Warm porcelain: `#f6f2e9`
- Soft paper: `#eee8dd`
- Clean surface: `#fffdf8`
- Deep aubergine ink: `#211a31`
- Raised dark: `#302545`
- Electric violet: `#6248e8`
- Deeper violet: `#5038cf`
- Acid lime: `#d6f36a`
- Soft lilac: `#ded8ff`
- Warm coral: `#ff7963`

The palette is original to this redesign. Porcelain and aubergine create a calm, legible foundation; violet represents invention and technology; lime and coral are used sparingly for energy and emphasis.

## Typography and layout

Space Grotesk supplies expressive, close-set display typography. DM Sans carries readable body copy. DM Mono is reserved for labels, indices and interface metadata. The page uses asymmetrical editorial layouts, a compact navigation, bold typographic hierarchy, tactile card edges and distinct section backgrounds.

## Signature 3D moment

The hero uses a lightweight Three.js scene: a faceted violet glass core, a lime wireframe, three orbital rings, satellite nodes and restrained warm/cool lighting. Pointer position and document scroll subtly influence orientation. A CSS illustration remains visible when WebGL or the CDN is unavailable.

## Motion and performance

- Top progress line tracks document scroll.
- Content groups reveal once as they enter the viewport.
- Project illustrations tilt slightly on pointer movement for fine-pointer devices.
- Hero orientation responds to pointer and scroll.
- Rendering pauses when the hero is off-screen or the document is hidden.
- Device pixel ratio is capped at 1.25 and the render loop is limited to roughly 30 fps.
- Reduced-motion preference keeps content visible and disables the animated scene.

## Content architecture

Hero; brand rationale; four directions; business process; AI mentor direction; technology access; selected work; product lab; operating principles; contact.

## Honesty constraints

Product directions are not presented as launched products. No customer counts, revenue, testimonials or performance claims are invented. Portfolio artwork is illustrative, not screenshots. No contact email is fabricated.

## Verification status

The source was checked for:
- JavaScript syntax and balanced HTML structure.
- Unique IDs and valid in-page anchor targets.
- Responsive navigation hooks and reduced-motion fallback.
- 3D CDN fallback, render-loop pause conditions and performance cap.
- Existing project URLs and external-link safety attributes.

A real browser/device visual pass is still required to verify actual rendering and performance at multiple viewport sizes. Do not treat source checks as proof that the deployed website has been visually tested.

