# Operational evidence HTML

Use this recipe for a private, portable operational or security-evidence report. The source may be live rows, tool receipts, static-analysis results, a system/physical diagram or supplied screenshots; do not invent a visual element merely because one evidence type is absent.

## Procedure

1. **Choose Monitor / Inspect as the primary surface.** Freeze exact artifact/environment identity, scope, cutoff and outcome in the evidence contract. In Leon-facing reports, expose only the subset needed to understand the decision; keep internal IDs, secondary clocks and cutoffs in the private source/manifest unless a visible disclosure is required. Do not use a marketing hero.
2. **Freeze the evidence contract before styling.** List the immutable source files, artifact hashes, tool/version identities and required claims. Define `Verified`, `Partial` and `Not performed` states; a timeout or unsupported analyzer stays adjacent to every conclusion it limits.
3. **Separate observation, interpretation and recommendation.** Label each layer in the copy. A tool import, capability string or matching timestamp is a review lead, not a vulnerability, identity match or cause. “No new high-severity finding” is not a clean bill of health.
4. **Preserve the requested physical composition.** If the brief specifies an AP icon, dashed RF link with RSSI and a terminal with the app inside, draw that literal map rather than replacing it with a generic architecture stack. Keep physical/radio evidence, on-device OS observations and server-received logs visibly separate.
5. **Show only decision-relevant structures and complete evidence.** Include every scoped entity in the underlying coverage calculation, including zero-event entities, but do not turn every calculated value into a visible card. For binary/security reports, compare the named artifacts in one aligned table and keep analysis coverage/status in the same row as each result. Add filters only when they materially help inspection; repeated status chips and controls are not substitute metrics.
6. **Embed supplied evidence when portability matters.** Use data URIs, preserve original pixels, and add numbered overlays, scope labels and captions stating what each image proves and does not prove. Do not silently crop contradictory or contextual evidence.
7. **Keep provenance verifiable, not decorative.** Recompute retained-file hashes before delivery and distinguish a hash copied from a receipt from one independently rechecked. Put tool release/checksum, runtime identity, input hashes and retained-output hashes in the visible page only when the audience needs them; otherwise retain them in the private manifest instead of adding a footer or provenance panel.
8. **Protect operational data.** Keep production/customer evidence outside Git by default, create files owner-only, avoid remote dependencies, remove absolute local paths, and exclude credentials, raw secret candidates and unnecessary payloads.
9. **Verify through `file://`.** Parse the final HTML, assert required source facts and evidence counts, confirm zero remote resources and console errors, inspect a primary desktop screenshot, and test 375 px for page-level overflow. Tables may scroll only inside a labelled region. Check print mode when a print control exists.
10. **Revise generated reports at the source.** For a screenshot-targeted removal, edit the generator before the rendered HTML, delete the whole dependency slice (markup, styles, DOM lookups, listeners and count updates), regenerate HTML and preview, and compare preserved evidence counts before delivery. A successful visual deletion is incomplete if stale JavaScript can still stop table rendering.

## Pitfalls

- Preserve the owner's spatial language; substituting a dashboard tile grid destroys the explanatory relationship the diagram is meant to show.
- Keep partial-analysis and not-performed limits beside the affected verdict; a distant disclaimer lets a polished page overstate coverage.
- Do not convert import names, exported symbols, tracker detections or candidate strings into confirmed vulnerabilities without caller/reachability or exploit evidence.
- Validate decoded images, parsed report rows and recomputed hashes, not only source-string presence; malformed data URIs and stale receipts can pass text checks.
- Check narrow viewports at the actual min-content source; global `overflow:hidden` only masks the defect.
- Remove screenshot-targeted controls as one dependency slice; orphaned DOM references or listeners can throw before the evidence table renders, even when the deleted controls look gone.
