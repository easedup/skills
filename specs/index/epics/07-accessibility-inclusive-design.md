# Epic 7 — Accessibility & Inclusive Design

**Priority:** Must
**Outcome:** Every seeker — including someone using a screen reader, navigating by keyboard only, or reading in a second language — can actually search and filter the catalog, not just view it.
**Best-practice reference:** WCAG 2.1 AA as a baseline expectation for any public-facing search/discovery product; assistive-technology announcements for dynamically-updating content (standard accessible-filtering practice — a facet sidebar that changes results without a page reload must say so to a screen reader, not just visually).

Nothing in this Epic should be marked as met on the strength of markup alone — every Story here requires actual verification (a screen-reader pass, a contrast check, a formal audit), not an assumption from how the markup looks.

---

## Story 7.1 — Search and filter without a mouse

**As a** Seeker using a screen reader or keyboard-only navigation, **I want** the search box, every filter control, pagination, and the detail view to be reachable and correctly labelled, **so that** I can use the full catalog without a mouse.

**Priority:** Must
**Acceptance criteria:**
- Every interactive control (search input, each filter checkbox, clear-filter actions, pagination, detail-view open/close) is reachable by keyboard alone, in a sensible order.
- Every control has been verified usable end-to-end with a screen reader, not just inspected in markup.

**Tasks:**
- [ ] Run and record a keyboard-only pass across search, filtering, pagination, and the detail view.
- [ ] Run and record a screen-reader pass across the same surfaces.

---

## Story 7.2 — Hear that the results changed

**As a** Seeker using a screen reader, **I want** to be told when applying a filter or search changes the result count, **so that** I know my action had an effect, even though nothing visually "navigated" anywhere.

**Priority:** Must
**Acceptance criteria:**
- A change in result count following a filter or query change is announced to assistive technology (e.g. via a live region), not only shown visually.
- The announcement states the new result count, not just "results updated."

**Tasks:**
- [ ] Announce result-count changes to assistive technology whenever a filter or query changes.
- [ ] Include the new result count in the announcement.

---

## Story 7.3 — Read content with sufficient colour contrast

**As a** Seeker with low vision or colour-vision deficiency, **I want** text, filter states, and interactive elements to meet minimum contrast requirements, **so that** I can use the catalog regardless of any per-catalog branding choices.

**Priority:** Must
**Acceptance criteria:**
- Every theme/branding variant is checked against WCAG 2.1 AA contrast minimums for text and for meaningful UI states (selected filters, active/focus indicators) before it ships.

**Tasks:**
- [ ] Define the contrast-check step a new or changed theme goes through before it ships.
- [ ] Audit every live theme/branding variant against WCAG 2.1 AA contrast minimums.

---

## Story 7.4 — Get a formal accessibility conformance statement

**As a** Catalog Curator (and, indirectly, anyone holding the product accountable), **I want** a documented accessibility conformance level, **so that** the team can state clearly what's been verified rather than claiming compliance informally.

**Priority:** Should
**Acceptance criteria:**
- A target conformance level (WCAG 2.1 AA is the recommended baseline) is explicitly chosen.
- An audit against that target is completed and documented, including known gaps and a remediation plan for each.

**Tasks:**
- [ ] Choose and document the target WCAG conformance level.
- [ ] Commission or run a full audit against that target.
- [ ] Document every known gap found, with an owner and a remediation plan.

---

## Story 7.5 — Search and read in my own language

**As a** Seeker whose first language isn't the catalog's primary language, **I want** to search and read resource metadata in my own language, **so that** I'm not excluded from using the catalog at all.

**Priority:** Could — situational, depending on the catalog's intended audience. Needs a deliberate scoping decision per deployment rather than being assumed as a baseline.
**Tasks:**
- [ ] Decide, per deployment, whether multilingual search/metadata is in scope at all, before scoping any platform-side work.
