# Epic 3 — Resource Results & Detail Presentation

**Priority:** Must
**Outcome:** A seeker can judge a result's relevance before clicking through, and get full detail on one resource without losing their place in the results.
**Best-practice reference:** result cards showing source, title, and a judgeable preview before clicking through (general web search); structured metadata distinct from free-text description, with explicit source attribution (library/discovery aggregator metadata models); large-result-set pagination (general web search and marketplace convention).

---

## Story 3.1 — Judge a result before clicking through

**As a** Seeker, **I want** each result to show enough context — where it's from, what it's called, and a short description — **so that** I can tell whether it's worth visiting before I leave the catalog.

**Priority:** Must
**Acceptance criteria:**
- Each result shows its title, its source (e.g. the originating site or system), and a short description/preview.
- Long descriptions are truncated consistently rather than breaking the result list's layout.
- The resource's type/format (where the catalog tracks one) is visually distinguishable at a glance, not only discoverable by opening the detail view.

**Tasks:**
- [ ] Show title, source, and a short description/preview on every result.
- [ ] Truncate long descriptions consistently without breaking the result list's layout.
- [ ] Show a resource's type/format as an at-a-glance visual cue on the result itself.

---

## Story 3.2 — Know how many results there are and what I searched for

**As a** Seeker, **I want** to see the total result count and the query/filters that produced it, **so that** I know whether I'm looking at 3 results or 3,000, and what produced that number.

**Priority:** Must
**Acceptance criteria:**
- The total result count is shown above the result list.
- The active query (if any) is shown alongside the count.

**Tasks:**
- [ ] Show the total result count above the result list.
- [ ] Show the active query alongside the count, when one is present.

---

## Story 3.3 — Get full detail on one resource without losing my place

**As a** Seeker, **I want** to open a resource's full detail — its complete description and every attribute it's tagged with — without navigating away from my current results and filters, **so that** I don't have to re-run my search to go back.

**Priority:** Should
**Acceptance criteria:**
- Opening a resource's detail does not discard the current query, filters, or scroll position in the result list.
- The detail view shows the resource's full description and every attribute category it's tagged under, grouped and labelled.
- A clear action lets the seeker visit the resource at its actual source.

**Tasks:**
- [ ] Open resource detail without discarding the current query, filters, or result-list position.
- [ ] Show the resource's full description and every tagged attribute, grouped by category.
- [ ] Provide a clear "visit the source" action from the detail view.

---

## Story 3.4 — Page through large result sets

**As a** Seeker, **I want** to move through a large result set in manageable pages, **so that** the catalog doesn't try to load everything at once or leave me unable to reach results beyond the first screenful.

**Priority:** Must
**Acceptance criteria:**
- Results are split into a defined page size.
- Previous/next controls are available and disabled appropriately at the first/last page.
- The current page and total page count are shown.

**Tasks:**
- [ ] Split results into a defined, consistent page size.
- [ ] Provide previous/next controls, correctly disabled at the first/last page.
- [ ] Show the current page and total page count.

---

## Story 3.5 — Tell resource types apart at a glance

**As a** Seeker, **I want** a resource's type or format to be visually obvious, **so that** I can skim a results page and pick out, say, only the videos or only the downloadable items.

**Priority:** Should
**Acceptance criteria:**
- Each known type/format has a distinct, consistently-used visual indicator across the results page and the detail view.
- An unrecognised or untagged type degrades to no indicator, rather than a broken one.

**Tasks:**
- [ ] Define a distinct, consistent visual indicator per known resource type/format.
- [ ] Apply it consistently across the results list and the detail view.
- [ ] Degrade gracefully (no indicator) for an untagged or unrecognised type.
