# Design Variants, Tweaks, and Anti-Slop Audit

Load this reference when a design assignment benefits from multiple structural directions, user-adjustable presentation controls, or an explicit visual self-audit.

## Variants

Default to three meaningfully different directions when exploration is requested or the brief is taste-dependent:

1. **Conservative** — closest to established patterns and lowest migration risk.
2. **Strong-fit** — the best interpretation of the stated outcome and context.
3. **Divergent** — a deliberately different composition that helps discover taste boundaries.

Vary layout, hierarchy, density, type scale, interaction, motion posture, or copy structure. Do not present color swaps as separate concepts unless color is the actual decision. Keep the strong-fit option primary, label the decision each variant tests, and consolidate once the user chooses; do not leave the deliverable as a pile of unresolved options.

## Tweak controls in portable HTML

When live comparison is useful, add a small in-page `Tweaks` panel for controls such as theme, layout, density, accent, type scale, motion, copy, or component variant.

- Keep the controls unobtrusive and hideable; the artifact must look finished with them hidden.
- Persist non-sensitive choices with localStorage when continuity helps.
- Do not autosave sensitive user inputs merely because visual settings are persistent.
- Keep control labels tied to the design decision being tested; avoid a playground of low-value knobs.

## Anti-slop baseline

Avoid these defaults unless the context earns them:

- blue/violet glossy gradients
- glassmorphism without a real depth system
- equal-weight icon + heading + sentence feature tiles
- decorative left accent rails
- oversized numbers used only to fill space
- rounded-square icon toppers above every heading
- centered stacks chosen instead of a real composition
- Inter or system-ui selected without intent
- fake dashboard metrics
- vague labels such as “Insights,” “Growth,” or “Optimize” without concrete content
- decorative SVGs pretending to be product evidence

Minimal is not automatically good, and dense is not automatically cluttered. Match the surface and task.

## Diagnose before repair

Score one point for each present tell; lower is better:

1. **Tech gradient** — glossy blue/violet/indigo treatment dominates.
2. **Generic tech hue** — the accent is indigo/violet by habit rather than context.
3. **Feature-tile grid** — repeated equal-weight cards replace prioritization.
4. **Accent rail** — a colored strip pretends to organize content.
5. **Unearned blur** — glass effects lack a coherent elevation model.
6. **Monument stat** — an oversized number occupies narrative space without helping a decision.
7. **Icon topper** — every heading receives a rounded-square icon.
8. **Center stack** — centering substitutes for composition.
9. **Default type** — typography was not chosen for the artifact.
10. **Wrong surface** — composition contradicts the task, such as a marketing hero on a monitoring console.

Write a short diagnostic naming only the tells that fired. Treat it as context, not an automatic edit list.

Repair by failure class:

- Tells 3, 8, 10: recompose the layout and revisit the surface choice; recoloring will not fix them.
- Tells 1, 2, 9: recolor or re-typeset deliberately.
- Tells 4, 5, 6, 7: remove decoration and restore hierarchy with scale, weight, alignment, and spacing.

Re-score after repair. Do not finalize while tells 3, 8, or 10 remain; they are structural causes, while the others are often symptoms.
