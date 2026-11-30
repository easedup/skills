# Epic 8 — Analytics, Feedback & Continuous Improvement

**Priority:** Should
**Outcome:** The team knows what's being searched for, filtered on, found, and missed, without having to guess or ship a separate analytics product.
**Best-practice reference:** search-query mining as a catalog-gap signal (common discovery-product practice: "what are people searching for that we don't have?"); proactive stakeholder reporting rather than dashboards nobody opens.

---

## Story 8.1 — Track what's actually being searched for and used

**As a** Product Analyst, **I want** every meaningful interaction — not just pageviews — tracked, **so that** I can tell the difference between "someone browsed," "someone searched and found something," "someone searched and found nothing," and "an agent called a tool."

**Priority:** Should
**Acceptance criteria:**
- Every agent-facing tool call (taxonomy lookup / get / search) is tracked, with outcome and timing.
- On-site searches are tracked distinctly from agent-facing search calls, so usage from each surface can be told apart.
- Every tracked event is attributable to its catalog, so cross-catalog and single-catalog reporting are the same underlying data.

**Tasks:**
- [ ] Track every agent-facing tool call with its outcome and timing.
- [ ] Track on-site searches as events distinct from agent-facing search calls.
- [ ] Attribute every tracked event to its catalog, so reporting can run with or without a scope filter.

---

## Story 8.2 — Get told what's happening, not have to go look for it

**As a** Product Analyst or Catalog Curator, **I want** a recurring digest of usage delivered to the team, **so that** I don't have to remember to check a dashboard to know whether anything's changed.

**Priority:** Should
**Acceptance criteria:**
- A recurring digest is delivered automatically to the team's existing communication channel.
- The digest breaks usage down by interaction type and gives a total.

**Tasks:**
- [ ] Deliver a recurring usage digest automatically to the team's communication channel.
- [ ] Break the digest down by interaction type, with a total.

---

## Story 8.3 — Dig into a specific question on demand

**As a** Product Analyst, **I want** to run an ad hoc report (most common searches, most-opened resources, recent errors) for one catalog or all of them, **so that** I can answer a specific question without waiting for the next scheduled digest.

**Priority:** Should
**Acceptance criteria:**
- A report can be run for all catalogs combined or filtered to one.
- Reports cover: interaction volume and latency, most-opened resources, most common search queries, and recent errors.

**Tasks:**
- [ ] Support running any report filtered to a single catalog or across all catalogs.
- [ ] Report the most-opened resources.
- [ ] Report the most common search queries.
- [ ] Report recent errors.

---

## Story 8.4 — Turn "nobody found this" into a curation backlog item

**As a** Catalog Curator, **I want** searches that return nothing surfaced as an actionable list, **so that** repeated zero-result queries become a prioritized gap in the catalog's coverage, not invisible failed searches.

**Priority:** Should — a catalog's core value proposition is comprehensive coverage, so this signal is more directly actionable here than in many other products.
**Acceptance criteria:**
- A report lists the most common queries that returned zero or low-relevance results, per catalog, over a chosen time window.
- The report is reviewable on a regular cadence, not a one-off.

**Tasks:**
- [ ] Define "zero or low-relevance" as a concrete, queryable threshold against tracked search events.
- [ ] Add a report that surfaces the most common queries meeting that threshold, per catalog.

---

## Story 8.5 — Get alerted when something's actually broken

**As a** Catalog Curator, **I want** to be proactively notified when tool or search error volume spikes, **so that** I find out from an alert, not from a seeker's issue report or a manual report run.

**Priority:** Should
**Acceptance criteria:**
- The recurring digest calls out error volume distinctly, not folded into total interaction counts.
- A standalone alert fires when error volume crosses a defined threshold.

**Tasks:**
- [ ] Break out error volume distinctly within the recurring digest.
- [ ] Define an error-volume threshold that triggers a standalone alert outside the normal digest cadence.
