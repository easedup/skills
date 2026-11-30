# Epic 9 — Platform Reliability & Findability

**Priority:** Must
**Outcome:** The catalog stays fast and available, is findable by conventional search engines without creating a crawler trap, and never leaves a seeker stranded.
**Best-practice reference:** fast, cached delivery (standard for any serious search product); canonical/indexable URLs that avoid duplicate-content crawler traps from filter-permutation URLs (standard SEO practice for faceted search); resilient degradation when a backend dependency fails (general reliability practice).

---

## Story 9.1 — Get results quickly, from anywhere

**As a** Seeker, **I want** searches and filter changes to respond fast regardless of where I am, **so that** exploring the catalog doesn't feel sluggish.

**Priority:** Must
**Acceptance criteria:**
- Search and filter responses are served with low latency regardless of the seeker's location.
- Cacheable responses carry explicit cache lifetimes.

**Tasks:**
- [ ] Serve search and filter responses with consistently low latency.
- [ ] Set explicit, sensible cache lifetimes on every cacheable response.

---

## Story 9.2 — Don't let filter combinations become a crawler trap

**As a** Product Analyst (on behalf of the catalog's findability), **I want** search engines to index a sensible, bounded set of catalog URLs rather than every possible filter-permutation URL, **so that** the catalog doesn't drown its own crawl budget or produce endless near-duplicate pages in search results.

**Priority:** Should
**Acceptance criteria:**
- Filter-permutation result URLs are either excluded from indexing or canonicalised to a stable, sensible URL.
- Resource detail pages and top-level category pages remain indexable, since these are the pages a seeker would actually want to find via a conventional search engine.

**Tasks:**
- [ ] Decide which URL shapes (filtered result pages, category pages, resource detail pages) should be indexable.
- [ ] Exclude or canonicalise filter-permutation URLs that shouldn't be indexed individually.
- [ ] Keep resource detail pages and top-level category pages indexable.

---

## Story 9.3 — Show something useful when a page doesn't exist

**As a** Seeker, **I want** a helpful page when I follow a broken or outdated link, **so that** I'm not left on a bare error with no way forward.

**Priority:** Should
**Acceptance criteria:**
- A missing page renders the catalog's normal shell around a clear "not found" message, not a bare text response.
- The not-found page offers at least one way forward: search, or a link back to the catalog's home.

**Tasks:**
- [ ] Render a missing page inside the normal catalog shell instead of a bare text response.
- [ ] Offer a clear next step from the not-found page.

---

## Story 9.4 — Get a usable catalog even with very little data in it

**As a** Seeker landing on a newly-launched or still-growing catalog, **I want** a sensible experience even when there's not much to find yet, **so that** the product doesn't look broken while it's still being populated.

**Priority:** Should
**Acceptance criteria:**
- An empty or near-empty catalog still renders its full normal shell (search box, filters where applicable) rather than a blank or error page.
- The zero/low-result state (Epic 1) handles this case identically to a genuinely over-narrow search.

**Tasks:**
- [ ] Render the full product shell on a catalog with very little or no data.
- [ ] Confirm the empty-result state handles this gracefully, consistent with a normal zero-result search.

---

## Story 9.5 — Keep working when search is having a bad day

**As a** Seeker, **I want** the rest of the catalog to keep working even if the search/filter backend is degraded, **so that** one subsystem's outage doesn't take the whole product down with it.

**Priority:** Must
**Acceptance criteria:**
- A backend failure returns a clear error state rather than crashing the page or any agent-facing tool call.
- Browsing an unfiltered view, and every other feature, remain unaffected by a degraded search/filter backend wherever technically possible.

**Tasks:**
- [ ] Return a clear error state from both the on-site experience and the agent-facing tools on a backend failure.
- [ ] Confirm a degraded search/filter backend doesn't take down unrelated features.
