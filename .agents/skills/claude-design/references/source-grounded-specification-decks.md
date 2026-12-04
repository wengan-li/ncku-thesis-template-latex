# Source-Grounded Specification Decks

Use this recipe when the input is a source document or legacy deck and the output is a concise HTML slide deck that proposes a product, policy, workflow, or business-rule specification.

## Procedure

1. **Extract and inventory the source before designing.**
   - Read PPTX/DOCX/PDF content with the document extractor or the owning document skill.
   - Record the source's mechanics, examples, explicit exclusions, and items marked out of scope.
   - Do not silently promote every extracted feature into the first implementation slice. Keep deferred items visible as roadmap capabilities, and name any feature consciously moved into core scope.

2. **Separate Intent, Expectations, and Context.**
   - Intent: one-sentence outcome and the few governing constraints.
   - Expectations: testable scenarios, recovery behavior, and the next owner checkpoint.
   - Context: extracted mechanics, external platform patterns, assumptions, and unresolved policy choices.
   - Keep implementation artifacts such as APIs, schemas, and screens deferred unless the user asked for them; a concise first draft should stabilize business behavior first.

3. **Normalize the source into one configuration grammar.**
   - Prefer reusable dimensions such as lifecycle, time, location/channel, audience, qualifying conditions, benefit, exclusions, conflicts, limits, settlement, and audit.
   - Consolidate repeated examples under a mechanic family instead of reproducing every source slide.
   - Preserve examples that expose order dependence, boundary behavior, or recovery risk; they are acceptance evidence, not decoration.

4. **Research only the load-bearing gaps.**
   - Use first-party platform documentation to test conflict resolution, limits, allocation, refund, concurrency, or governance patterns.
   - Register citations at retrieval time.
   - Treat external sources as evidence that a pattern exists, not as authority for the product's owner decisions.
   - For rule-heavy specifications, obtain a bounded independent challenge focused on the one or two strongest failure modes; fold corrections into the draft and leave consequential choices as explicit owner decisions.

5. **Draft the content before writing HTML.**
   - A strong concise sequence is: outcome/scope → configuration contract → mechanic catalogue → eligibility/exclusions → decision/conflict engine → quota/concurrency → refund/recovery/audit → acceptance scenarios → owner decisions → sources.
   - Create a companion Markdown content draft when citations are involved. Verify the source ledger against that prose, then transfer the numbered citations and mechanically rendered source list into the deck.
   - Cite externally sourced factual patterns. Do not cite owner intent, source-document facts supplied by the user, proposed product defaults, or acceptance criteria as though an outside platform decided them.

6. **Build a portable presentation artifact.**
   - Use a 1920×1080 fixed canvas scaled to the viewport, stable slide IDs, keyboard navigation, visible slide count, localStorage continuity, and print CSS that exposes every slide.
   - Use one main idea per slide. Prefer flow, matrix, lifecycle, or decision layouts over a repeated field of equal-weight feature cards.
   - Keep the sources slide legible; abbreviated display URLs are acceptable when the full URL remains in the link target.

7. **Validate behavior and every slide state.**
   - Open the file directly with `file://` at a 1920×1080 browser viewport.
   - Exercise previous/next keyboard navigation and confirm the active slide changes.
   - Inspect representative dense slides and the sources slide visually.
   - Iterate through all slides and detect clipped descendants where `scrollHeight > clientHeight` or `scrollWidth > clientWidth` under hidden overflow.
   - Emulate print media and confirm all slides are displayed and the document height contains one page per slide.
   - Report what was actually checked: slide count, navigation, clipping, print layout, console state, and citation verification.

## Pitfalls

- **Preserve the source boundary before simplifying it** — otherwise a concise rewrite can quietly turn explicit out-of-scope mechanics into promised v1 behavior.
- **Compare final legal outcomes when a rule depends on interacting benefits** — comparing isolated headline discounts hides ordering, allocation, and eligibility effects.
- **Make concurrency and recovery one lifecycle** — limits, payment failure, cancellation, void, and refund semantics drift when specified on separate slides without shared states.
- **Keep proposed defaults visually distinct from approved policy** — a polished deck can make an unresolved choice look decided.
- **Do not tune citation coverage by adding decorative citations** — specification prose is often mostly owner intent and proposed behavior, so verify mapping strictly while calibrating coverage only to source-bearing claims.
- **Do not treat a single clean screenshot as deck verification** — hidden overflow, broken later slides, keyboard failures, and print-only defects survive first-slide review.
