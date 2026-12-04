# LEPOS minimal incident-report style

Use this reference for LEPOS Wi-Fi/connectivity incident reports and for screenshot-led revisions to the same artifact family.

## Intent

Build a private **Monitor** surface that explains the incident in seconds. The reader should understand the physical link, the Android/LEPOS responsibility boundary, the event timeline and the supporting AP evidence without reading paragraphs.

The preferred outcome is not a dashboard full of controls. It is one calm, evidence-led page with a literal connection diagram, a compact event table and the supplied screenshots.

## Visual system

Take tokens from the live LEPOS documentation system before designing:

- `lepos-platform-services-v2/docs/design-system/lepos/tokens.json`
- `lepos-platform-services-v2/docs/design-system/lepos/components/bundle.css`

Current preferred light palette:

- page `#eceef0`
- panel `#f6f7f8`
- sunken `#e9ecef`
- line `#cdd4da`
- ink `#16222b`
- muted `#55646f`
- accent teal `#0b5d6b`
- accent-soft `#e2eff1`
- success `#1d6b3a`
- warning `#8a5a00`
- issue `#a3261c`
- estimate `#3a4f8a`

Use IBM Plex Serif for headings, IBM Plex Sans for body text and IBM Plex Mono for metadata when available, with system fallbacks. Keep portable reports free of remote font, CSS, JavaScript and image dependencies.

Use square panels, 1 px hairline borders, a restrained teal rule and no decorative shadows. Reserve rounded shapes for the physical terminal, tiny chips and pills. Do not use warm beige, generic SaaS blue, gradients, glass effects or decorative cards.

## Header and scope

Use the literal filename requested by the owner. A proven pattern is:

`YYYYMMDD-<event>-wifi-incident report.html`

Keep the visible header minimal:

- one title, such as `Clockenflap Wi-Fi incident report`
- no eyebrow such as `IR · Incident report · LEPOS production`
- no top navigation links

The first scope panel should show only the local date/time window and a short scope line such as `TamJai + 7-11 · connectivity logs`. Do not show internal business-line IDs in the final presentation. Keep exact IDs in the private extraction evidence, not in the visual summary.

Use only decision-relevant metrics. The default top row has three metric cards: connectivity-log count, registers with changes, and Wi-Fi/unknown/cellular counts. Do not add a median/max upload-lag card to the minimal presentation; retain lag in private calculations. Values belong to the specific incident and must be derived, never hard-coded into the reusable template.

Do not add a provenance/cutoff footer to the minimal presentation. Keep the extraction cutoff and read-only receipt in private source evidence.

## Connection diagram

Preserve the owner's spatial model, but keep it compact:

1. Wi-Fi icon only on the left; omit `Ubiquiti / UniFi AP` and radio-detail labels.
2. Short dashed RF link in the middle.
3. Simplified PAX A920 with LEPOS inside.
4. A short `Can` / `Can’t` panel on the right.

Use a shallow canvas such as `1220 × 270`; the diagram should not dominate the report. On desktop, keep the reading column around 1180 CSS px and cap the map panel near 980 px so the whole connection section stays below roughly 300 px including its heading. The A920 should contain exactly two outlines: the outer terminal and one inner LEPOS box. Use plain text plus a vertical arrow for the rest.

Do not shrink the fixed desktop SVG until its labels become unreadable on mobile. Below the narrow breakpoint, replace it with a compact responsive AP → RSSI → A920/LEPOS flow plus two short capability lines. Keep the same semantic order and wording. A mobile screenshot with no horizontal overflow is not sufficient if the diagram text is too small to read.

Put RSSI and its cautious interpretation above the dashed link. Do **not** put the RSSI label inside a filled or bordered box: the box obscures the dashed line. Keep the complete dashed path and arrow visible.

A concise physical-link label is:

- `−56 dBm`
- `strong · ≈ 4–9 m indoors`

Do not add a separate estimate note under the map in the minimal presentation; `≈` already marks the range as approximate. Do not leave a dangling asterisk when the footnote is removed. Keep path-loss assumptions and equations in private analysis notes when needed.

Inside the two-outline A920, use only:

- `LEPOS`
- `Android Network`
- `real-time alert`
- `PAX A920`

The right-side capability panel should use:

- `Can`
- `Listen and report network changes`
- `Can’t`
- `Change Wi-Fi settings`

Do not use `How it works`, multiple nested boxes or the longer jargon-heavy version (`RSSI, channel, SSID, client`, `current transport changed`, `Wi-Fi / cellular / unknown`, `OS callback → LEPOS listener`) when the report is for a broad incident audience. Do not add separate `App logs` / `AP evidence` summary cards below the map unless the owner asks for them.

## Event table

For the minimal incident report, use four columns only:

1. `Event Time (HKT)`
2. `Register`
3. `OS network state`
4. `AP evidence`

Remove these columns from the final presentation:

- `Received HKT`
- `Upload lag`
- `Business line`
- `Device`
- `Serial`

Render event time as `HH:MM:SS`; remove milliseconds. Keep server-receive time, upload lag, business line, device and serial in the private source data when they are needed for audit or calculations, but do not expose them in the simplified table.

If controls were explicitly removed, render all rows directly and delete the corresponding markup, DOM lookups, listeners and count-update code together. Stale JavaScript must not prevent table rendering.

## Screenshot evidence

Embed supplied screenshots as data URIs for offline use. Keep original pixels and add only a small numbered marker plus one concise factual caption per image. Mark out-of-scope examples as context only.

Good captions state the visible signal/event and the identity limit. Avoid repeating the same clock, causation and mapping warning in every card; one clear report-level evidence-limits section is enough.

## Copy discipline

Every sentence must answer one of these questions:

- What changed?
- Where was it observed?
- What can LEPOS do?
- What can LEPOS not do?
- What is uncertain?

Prefer short direct statements. Remove repeated scope explanations, implementation jargon, business IDs, long method prose, decorative headings and navigation that does not help the incident reader.

Keep essential uncertainty:

- `unknown` is not proof of AP loss;
- similar timestamps do not prove device identity or causation; keep this in private analysis or the one evidence caption it limits, not a standalone `Time is not identity` card by default;
- RSSI distance is an estimate, not measurement;
- LEPOS observes Android network state but does not configure Wi-Fi.

## Data and generator rules

Edit the canonical builder first, then regenerate HTML and preview. Never hand-edit only the generated HTML.

Normalize variable-length fractional seconds before parsing source timestamps. Keep device-event and server-receive clocks separate in source calculations even when only device event time is displayed.

Keep private production reports outside Git by default. Use owner-only permissions (`0600`), exclude credentials and unnecessary raw payloads, and do not add remote dependencies.

## Verification contract

Before delivery, verify the final `file://` artifact, not only the builder:

- exact report title and filename
- expected source/output row count
- four table headers and four cells per row
- `Event Time (HKT)` values match `HH:MM:SS` with no milliseconds
- expected embedded-image count and zero broken images
- AP → A920 dashed line is complete
- RSSI text remains, its label group has no box, and no dangling footnote marker remains
- exactly three top metric cards remain; no upload-lag card is visible
- no standalone estimate note, `Time is not identity` card or provenance footer remains
- simple diagram copy is present and old jargon is absent
- desktop layout has no page-level horizontal overflow
- 375 px mobile layout has no page-level overflow; table may scroll inside its own container
- final HTML and preview are owner-only

When the owner marks a screenshot with red strike-throughs or circles, treat the marked region as the precise edit boundary. Remove the full dependent slice, regenerate, and re-verify retained rows/images before delivery.
