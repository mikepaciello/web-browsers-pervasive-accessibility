# TPAC 2026 Breakout: Summary for the a11yedge Capabilities Workstream

**Session:** *The Browser as a Universal Interpreter* · W3C TPAC 2026 breakout · 28 October 2026
**Chair:** Michael G. Paciello · **Demo:** Dr. Gregg C. Vanderheiden · **In-room:** Steve Faulkner
**Prepared by:** M. Paciello, 11 November 2026 · Draft for the a11yedge Capabilities workstream

## What happened

The breakout made the case that the browser should act as a **user-controlled universal interpreter** —
repairing and personalizing any page on the user's own device — building on this group's *Accessibility at
the Edge* framework and its user-authorized / source-authorized distinction. Gregg Vanderheiden's local
proof of concept (~1 person-month, on a five-year-old laptop) lifted non-conforming pages to roughly
**50% of WCAG A, 50% of AA, 35% of AAA, and 50% of current WCAG 3**, and goes beyond testable criteria to
per-individual adaptation.

**Headline outcome: Google Chrome participated substantively** — a Chrome rendering lead and a DevRel
engineer on the on-device Prompt API the approach depends on. Their "fascinating… very ambitious," plus a
request for the paper and code, is engaged interest from the vendor the enabling technology comes from.

## What the room told us (six concerns = six design requirements)

The discussion converged on a clear steer: **standardize the user-settings / capabilities surface and the
author opt-out controls — not the AI output** (which is non-deterministic and untestable). The six concerns
map cleanly onto capabilities work:

1. **Scale & DOM safety** (Chrome) — start with deterministic, non-DOM-rewriting adaptations; sandbox any change.
2. **Prompt-injection / sensitive flows** (Chrome, Cisco) — a standardized author opt-out capability (e.g. authentication).
3. **Interoperability** (W3C, Mitchell Evan) — conformance targets the settings surface, not model output.
4. **Responsibility / liability** — user-initiated, on-device, author's duty unchanged; every change visible and revertible.
5. **Content-provider data flow** (BBC) — a standard, consented, allow-listed feedback channel to sites.
6. **Sustainability** (BBC, Steve Faulkner) — deterministic by default; AI only when required; repair once, not every load.

**Reframe from the room (Mitchell Evan):** lead with "even one criterion solved in the browser and lifted
off the author is worth doing" — the precedent exists (WCAG 4.1.1 Parsing was retired because browsers
solved it). Hold the 86/96/97% projections for funding and vision audiences, not engineering ones.

## Five key action items

1. **Adopt a browser / AI-adaptation workstream within a11yedge** — establish the browser-as-universal-
   interpreter work as a capabilities workstream here, building on the group's Nov 2025 capabilities report.
2. **Draft the "smallest standardizable surface" explainer** — define the user-settings, capabilities, and
   author opt-out surface (explicitly not the AI output) as the group's next deliverable.
3. **Specify a deterministic "beachhead" capability set** — the no-AI, non-DOM-rewriting adaptations
   (sizing, spacing, contrast, link de-duplication, abbreviation/idiom expansion) that answer the scale,
   security, and sustainability concerns by construction and give vendors a safe first target.
4. **Convert Chrome's engagement into participation** — invite the two engaged Chrome contacts into the
   workstream and request a technical review of the beachhead surface against the Prompt API's constraints.
5. **Publish the minutes and the six-concern → design-requirement table** — make the breakout a
   referenceable input for the workstream and pre-empt the same objections next cycle.

---
*Companion document (TPAC Breakout — Analysis, Action Items, and Industry Strategy) has the full analysis
and strategy. POC figures are Gregg Vanderheiden's; some TPAC speaker attributions are being confirmed
against the official record.*
