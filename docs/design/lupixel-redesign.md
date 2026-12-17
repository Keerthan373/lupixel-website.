# Lupixel website redesign

## Verdict

**Approve with changes — implementation uploaded; browser verification remains open.**

The site has been rebuilt around the Charles design guidance. Source-level checks are included below. It has not yet been inspected in a real browser or deployed, so this is not a claim of final visual sign-off.

## Direction

**Product:** Lupixel helps people and small businesses understand technology and use it where it solves a real problem.

**Character:** direct, curious, practical.

**World:** a working field notebook in a bright, human technology studio.

**Moment:** the hero's field note — three diagnostic questions (people, problem, purpose) before choosing a tool.

**Signature:** the small field-note language and the path from Listen → Understand → Build → Learn.

**Concept:** technology should make more sense before it is asked to do more.

### Directions considered

1. **Dark technical console:** rejected because it makes Lupixel look like a narrow infrastructure/security product.
2. **Bright generic AI landing page:** rejected because a gradient hero, feature-card grid and decorative orb say nothing about Lupixel's actual point of view.
3. **Editorial working field note:** chosen. The hero visual is a miniature working artefact that communicates the method. The rest of the page carries that same practical, annotated editorial language.

The alternatives were evaluated as design directions; a separate rendered side-by-side prototype comparison has not been produced.

## System

- Paper: `#f6f3eb`; secondary paper: `#eae6da`; white surface: `#fffdf7`.
- Ink: `#17233f`; muted copy: `#58647b`; quiet metadata: `#788196`.
- Primary action: `#2948e8`; darker interaction state: `#1d35b7`.
- Accent colours: orange `#ed6548` and lime `#d8ed86`, used selectively.
- Type: Space Grotesk for display; DM Sans for body, navigation and labels.
- Layout: one shared content width and gutter system; asymmetric editorial sections; rows for the four directions; two-column project layout; mobile recomposition rather than scaled desktop.
- Surface rule: one depth cue per surface. Borders or a shadow, not a stack of effects.
- Motion: no scroll-triggered entrance animation and no ambient motion that delays reading. Hover adds feedback only on fine pointers. Reduced-motion preference is respected.
- Interaction: real anchors for navigation, an accessible mobile menu button, Escape-to-close and visible keyboard focus.

## What changed

- Rewrote the page copy to remove repeated explanations and make the brand's point of view more concrete.
- Replaced the abstract hero composition with a field-note artefact that explains Lupixel's problem-first method.
- Simplified the type system and restrained the palette to one primary action colour plus two purposeful accents.
- Removed scroll reveal and marquee motion that added activity without explaining a state change.
- Reworked the navigation, business process, young-minds concept, technology-access section, portfolio and product lab around the same system.
- Kept project statuses explicit and retained only the existing verified destinations.
- Added responsive layouts, a skip link, keyboard focus treatment, touch-sized mobile navigation and reduced-motion handling.

## Principle decisions

- **Content before layout:** real Lupixel pillars and project statuses shape the sections.
- **One primary action:** the hero has one filled action and one quieter text link.
- **One style language:** one display face, one reading face, one spacing/gutter system and consistent surface treatment.
- **Subtract before adding:** removed repeated copy and decorative motion rather than filling every section with cards.
- **Motion carries meaning:** navigation state changes; no automatic page-load or scroll entrances.
- **Every state:** mobile navigation supports open, close, link selection and Escape.

## Honesty constraints

- Product directions are not presented as launched products.
- No customer counts, revenue, conversion improvements, testimonials or outcomes are invented.
- Portfolio artwork is illustrative, not a product screenshot.
- No contact email is fabricated; the CTA points to the founder's GitHub profile until a preferred channel is supplied.

## Verification

Source checks performed after the rewrite:
- JavaScript syntax parsed.
- IDs and in-page navigation targets checked for duplicates/missing targets.
- External links using new tabs checked for `rel="noopener noreferrer"`.
- Responsive breakpoints, visible focus styles, skip navigation and reduced-motion rules checked in source.

Still open:
- Render and inspect at 360, 390, 768, 1024, 1280, 1440 and 1920+ px.
- Inspect mobile menu and keyboard interaction in a real browser.
- Check computed contrast on rendered surfaces and test external project links.
- Capture and inspect screenshots; no browser-frame or frame-by-frame motion review has been completed.
- Add a social preview image once a final visual asset is available.

## Reference

Design guidance informed by [Charles' skills](https://github.com/LemonFace0309/charles-skills), especially `charles-design-principles`, `charles-unreasonable-craft`, `charles-polish`, `charles-color-analysis` and `charles-ux-animation`. This is an original implementation, not a copy of the repository's code or assets.
