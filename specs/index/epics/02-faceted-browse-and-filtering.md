# Epic 2 — Faceted Browse & Filtering

**Priority:** Must
**Outcome:** A seeker narrows a large catalog down by the attributes that actually matter to them, without ever hitting a dead end or losing track of what's active.
**Best-practice reference:** live facet counts computed against every *other* active filter, so a facet's own alternatives never disappear (faceted e-commerce/marketplace search — Amazon, eBay, and comparable conventions); multi-select within a category, clear-all (same source); hierarchical classification facets distinct from flat tags (library/discovery aggregator metadata models).

---

## Story 2.1 — Narrow results by attribute

**As a** Seeker, **I want** to filter results by the attributes that matter for my catalog's domain (type, category, level, access requirements, etc.), **so that** I can get from "everything" to "exactly the kind of thing I want" without reading through irrelevant results.

**Priority:** Must
**Acceptance criteria:**
- Filter options are grouped by attribute category, with a human-readable label per category.
- Selecting a filter option narrows the result set immediately.
- More than one option can be selected within the same category, broadening (not narrowing) results within that category — while selections across different categories narrow results, combined.

**Tasks:**
- [ ] Group filter options by attribute category with human-readable labels.
- [ ] Apply a selected filter option to narrow results immediately.
- [ ] Support multi-select within a category (options within the same category combine as "any of these"), with selections across categories combining as "all of these."

---

## Story 2.2 — See how many results each option would leave

**As a** Seeker, **I want** to see a live count next to each filter option, **so that** I know whether selecting it is worth doing before I click it.

**Priority:** Must
**Acceptance criteria:**
- Every visible filter option shows a count of how many results it would match given the rest of the current filters.
- Counts update whenever the active filters change.

**Tasks:**
- [ ] Show a live result count next to every visible filter option.
- [ ] Recompute every shown count whenever the active filter set changes.

---

## Story 2.3 — Never filter myself into a dead end

**As a** Seeker, **I want** every option within the category I'm currently adjusting to stay visible and selectable, even after I've already selected one or more options in that same category, **so that** I can broaden my own selection without first clearing it.

**Priority:** Must
**Acceptance criteria:**
- A filter category's own displayed counts are computed excluding that category's own currently-active selections (only the *other* active categories narrow it) — so selecting one option in a category never makes a sibling option in that same category disappear or show zero.

**Tasks:**
- [ ] Compute each category's displayed counts against every *other* active category's filters, excluding its own.
- [ ] Verify a sibling option within an active category never incorrectly shows as unselectable.

---

## Story 2.4 — Combine search with filters

**As a** Seeker, **I want** to type a query and apply filters at the same time, **so that** I can narrow by both meaning and attribute in one pass.

**Priority:** Must
**Acceptance criteria:**
- A query and any number of filters can be active simultaneously, narrowing the result set by both.
- Facet counts reflect the combination of the active query and the active filters, not just the filters alone.

**Tasks:**
- [ ] Support an active query and active filters applying together.
- [ ] Ensure facet counts reflect the combined query + filter state.

---

## Story 2.5 — Clear filters easily

**As a** Seeker, **I want** to clear one filter or all of them in one action, **so that** I can start over without manually unchecking every option.

**Priority:** Must
**Acceptance criteria:**
- Removing a single active filter is a one-click action from wherever that filter is shown as active.
- A "clear all filters" action is available whenever at least one filter is active, and shows how many are currently active.

**Tasks:**
- [ ] Support removing a single active filter in one action.
- [ ] Offer a "clear all" action, visible only when filters are active, showing the active count.

---

## Story 2.6 — Filter by a structured classification, not just a flat tag

**As a** Seeker (and a Catalog Curator maintaining the taxonomy), **I want** some attributes to support a strict hierarchy or an external framework's own coding scheme — rather than every attribute being a flat, independent tag, **so that** a catalog aligned to a formal classification system can be filtered the way that system is actually structured.

**Priority:** Could — depends entirely on whether the catalog's domain has a formal external classification system to align to.
**Acceptance criteria:**
- Where a formal hierarchical classification applies, a resource can be tagged with its position in that hierarchy (not just a flat label).
- Filtering can still happen at any level of that hierarchy, not only at the leaf.

**Tasks:**
- [ ] Decide, per catalog, whether any attribute needs hierarchical/structured classification support versus flat tagging.
- [ ] Where it's needed, support tagging a resource against a specific position in an external hierarchy.
- [ ] Support filtering at any level of that hierarchy.
