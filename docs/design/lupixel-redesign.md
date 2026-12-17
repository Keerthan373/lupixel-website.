# Lupixel website — cinematic 3D redesign

## Direction

**Human potential, amplified by technology.** This version replaces the rejected flat editorial look with a cinematic dimensional environment: deep navy, raised structural surfaces, a warm amber key light and a cool blue rim light.

## Reference palette

The site uses the exact named `night-amber` palette from [Charles' 3D explainer toolkit](https://github.com/LemonFace0309/charles-skills/tree/main/skills/editing/charles-3d-explainers):
- Backgrounds: `#0d1626`, `#04060b`, `#0a1322`
- Structural darks: `#111a28`, `#122132`, `#152539`, `#1b2a44`
- Warm key / action: `#ffb43c`; core highlight: `#eed5b1`
- Cool secondary / rim: `#5aa8ff`, `#6fa8ff`
- Haze: `#7f8fb2`

Amber is the single warm action accent; blue is reserved for rim light, depth and secondary cues.

## Signature 3D moment

The hero is a real-time Three.js scene: a metallic low-poly core, amber wireframe, three orbital rings, satellite nodes, sparse star field and contrasting warm/cool light sources. The object responds to pointer position and page scroll.

## Motion

- Scroll progress maps document progress to a top-line scale.
- Sections and content groups reveal once as they enter the viewport.
- Pillar and project surfaces use pointer-driven perspective tilt on fine pointers.
- Hero orientation and camera position respond to pointer and scroll.
- Rendering pauses when the 3D scene is off-screen or the document is hidden.
- Device pixel ratio is capped at 1.35 and geometry is deliberately low-poly.
- Reduced-motion preference disables the animated scene and scroll reveals.
- CSS fallback art remains if WebGL or the Three.js CDN is unavailable.

## Content architecture

Hero; brand rationale; four directions; business process; AI mentor direction; technology access; selected work; product lab; operating principles; contact.

## Honesty constraints

Product directions are not presented as launched products. No customer counts, revenue, testimonials or performance claims are invented. Portfolio artwork is illustrative, not product screenshots. No contact email is fabricated.

## Verification

Source checks: JavaScript syntax, unique IDs, in-page anchor targets, external link safety, reduced-motion handling, fallback art and render-loop pause conditions.

Still open until browser-tested:
- Render at 360, 390, 768, 1024, 1280, 1440 and 1920+ px.
- Confirm Three.js CDN load, WebGL startup, resize and scroll-driven orientation in real browsers.
- Inspect frame pacing on older integrated graphics and a mid-range phone.
- Test mobile navigation and keyboard interactions.
- Verify project links and deployed social preview.

## Reference

[Charles' skills repository](https://github.com/LemonFace0309/charles-skills), especially `charles-3d-explainers` (`night-amber`), `charles-design-principles`, `charles-color-analysis`, `charles-ux-animation` and `charles-polish`. The site implementation is original; the named palette and design principles are attributed above.
