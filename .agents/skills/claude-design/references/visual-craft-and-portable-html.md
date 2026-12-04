# Visual Craft and Portable HTML

Load this reference when a standalone artifact needs a framework decision or deeper visual-craft rules beyond the core workflow.

## Plain HTML versus React

Use plain HTML/CSS/JS by default for portable one-file artifacts.

Introduce React only when at least one condition materially improves the deliverable:

- the artifact has meaningful application state
- variants or controls are substantially clearer as components
- interaction complexity warrants component lifecycle and composition
- the target implementation is React/Next.js and fidelity to that stack matters

For CDN React in a standalone file:

- pin exact library versions
- avoid unpinned aliases such as `react@18`
- avoid `type="module"` unless import semantics are genuinely needed
- do not create multiple global objects with generic names such as `styles`
- use artifact-specific global names
- when splitting Babel scripts, attach genuinely shared components explicitly to `window`

In an existing repository, use its package manager, components, tokens and architecture instead of inserting a parallel standalone runtime.

## Typography

Use the existing type system when one exists. Otherwise choose a posture deliberately:

- editorial: serif or humanist headline with restrained sans body
- software/productivity: precise sans with strong numeric treatment
- luxury/minimal: few weights and disciplined spacing
- technical: mono as an accent, not everywhere
- deck: large, clear, high-contrast text

Keep font families and weights few. Use type scale, weight and spacing to create hierarchy before adding boxes, icons or color. Avoid overused defaults when a stronger fit is available.

## Color

Use brand tokens first. Otherwise define a small system containing neutral background/surface, primary ink, muted text, border, one accent, and only the semantic danger/success colors the artifact needs.

- Prefer one primary accent unless the brief requires a broader palette.
- Use perceptually coherent color construction such as oklch when browser support permits.
- Check contrast for important text and controls.
- Do not invent many colors to compensate for weak hierarchy.

## Composition and density

Design with scale, whitespace, density, alignment, repetition, contrast and interruption.

- Avoid making every section the same card grid.
- Product surfaces prioritize comprehension and action speed over decoration.
- Marketing/learning surfaces land one main idea per section.
- Monitoring surfaces show only data that changes a decision or action; do not fill them with decorative metrics.

## Motion

Use motion to clarify state change, preserve continuity, reduce loading anxiety, or add restrained control tactility.

Do not use motion that loops without purpose, delays the user, calls attention to itself, or masks weak hierarchy. Respect `prefers-reduced-motion` for non-trivial animation.
