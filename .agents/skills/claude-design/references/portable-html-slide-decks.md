# Portable HTML slide decks and PDF export

Use this recipe when converting a long report into a page-by-page presentation that must still open locally and export predictably to PDF.

## Procedure

1. **Freeze the source and preserve the long-form artifact.** Treat slide conversion as a new presentation layer. Keep the original report unchanged, create a separate `*-slides.html`, and export a sibling `*.pdf`. Condense one decision or evidence claim per slide; do not silently drop qualifications, unresolved limits, or the distinction between observation and interpretation.
2. **Build one fixed 16:9 canvas.** Use a 1920×1080 slide surface and scale the whole deck to the available viewport. Give every slide a stable ID, title, and visible `NN / NN` count. Keep slide body text about 24px or larger; move hashes and dense provenance to a dedicated appendix slide rather than shrinking the main story.
3. **Make page-by-page reading real.** Show exactly one slide on screen. Support Previous/Next buttons and `ArrowLeft`, `ArrowRight`, `PageUp`, `PageDown`, Space, Home, and End. Persist the current index in `localStorage`, mirror it in the URL hash, set `aria-hidden` on inactive slides, move focus to the active slide after navigation, and announce the new slide through an `aria-live` status node. Keep controls at least 44px high.
4. **Define print as a separate layout.** Use `@page { size: 13.333333in 7.5in; margin: 0; }`. In print media, remove the viewport transform, hide navigation, force every slide to `display:block`, give each slide the exact page size, and use `break-after: page` except on the final slide. Enable `print-color-adjust: exact`. A screen-perfect deck is not automatically print-perfect because print CSS changes font metrics, units, and flow.
5. **Export with a headless browser.** Open the final `file://` artifact, then call Chrome DevTools `Page.printToPDF` with `printBackground=true`, `preferCSSPageSize=true`, no margins, and landscape 16:9 paper dimensions. Save the returned bytes directly; do not rasterize the HTML first.
6. **Verify the interactive deck.** Confirm the source contains no unintended remote dependencies or local absolute paths. At the primary viewport, assert one active slide, correct count, zero page-level overflow, and zero external resources. Exercise actual keyboard events, not only JavaScript `.click()`. Visit every slide and check `scrollHeight == clientHeight`; also compare the lowest content edge with the footer edge so hidden overflow cannot mask footer overlap.
7. **Verify the exported PDF independently.** Use a PDF parser to require exactly one page per slide, consistent 16:9 media boxes (Chrome commonly emits 960×540 points for this CSS page size), rotation 0, and non-empty text on every page. Render representative pages and an all-page contact sheet for visual review. Inspect the busiest page, the cover, one middle page, and the final evidence page for clipping, overlap, tiny text, missing backgrounds, and footer collisions.
8. **Protect private reports.** Keep operational or security decks outside Git unless explicitly requested, avoid remote fonts/assets, remove temporary prompts and previews after validation, and set both HTML and PDF to owner-only mode when they contain private evidence.

## Minimal implementation shape

```css
.deck { width: 1920px; height: 1080px; transform: scale(var(--scale)); }
.slide { display: none; width: 1920px; height: 1080px; overflow: hidden; }
.slide.active { display: block; }

@page { size: 13.333333in 7.5in; margin: 0; }
@media print {
  .controls { display: none !important; }
  .deck { position: static; width: auto; height: auto; transform: none !important; }
  .slide, .slide.active {
    display: block !important;
    width: 13.333333in;
    height: 7.5in;
    break-after: page;
    print-color-adjust: exact;
  }
  .slide:last-child { break-after: auto; }
}
```

## Pitfalls

- **Inspect the PDF, not just browser slides** — print media can reflow a callout into the footer even when screen offsets have ample room.
- **Force inactive slides visible in print** — the screen rule `display:none` otherwise exports only the active page.
- **Validate every page count programmatically** — a visually plausible PDF can contain a missing slide or an extra blank page.
- **Keep slide and report roles separate** — slides optimize paced reading; the original report remains the complete audit surface.
- **Do not use global overflow hiding as proof of fit** — it can conceal clipped text; compare content and footer geometry before export.
