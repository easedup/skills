# Epic 5 — Trust, Provenance & Resource Quality

**Priority:** Must
**Outcome:** Every resource is honestly attributed to where it actually lives, and the catalog doesn't quietly accumulate dead links or stale, mistagged entries.
**Best-practice reference:** explicit source attribution and "visit the original" links (library/discovery aggregator metadata models); link-health and metadata-currency checks as an ongoing curation responsibility, not a one-time import (general catalog/data-quality practice).

---

## Story 5.1 — Know where a resource actually lives

**As a** Seeker, **I want** every result to clearly show where it's hosted and link straight to it, **so that** I know I'm leaving the catalog for a specific, identifiable destination.

**Priority:** Must
**Acceptance criteria:**
- Every result and detail view shows the resource's source (e.g. the hosting domain or system name).
- The link to the resource opens its actual source location, not an intermediate redirect page that obscures it.

**Tasks:**
- [ ] Show each resource's source on both the result card and the detail view.
- [ ] Link directly to the resource's actual source location.

---

## Story 5.2 — Know the usage terms for a resource

**As a** Seeker, **I want** to see any licensing or usage terms attached to a resource, **so that** I know what I'm allowed to do with it before I use it.

**Priority:** Should — depends on whether licensing information is available for the catalog's domain; where it is, this is expected.
**Acceptance criteria:**
- Where a resource's metadata includes licensing/usage terms, they're shown on its detail view.
- Absent, rather than showing a misleading default, for a resource with no such metadata.

**Tasks:**
- [ ] Show licensing/usage terms on a resource's detail view, where its metadata includes them.
- [ ] Show nothing (not a misleading default) when no such metadata exists.

---

## Story 5.3 — Trust that a link isn't dead

**As a** Seeker, **I want** some assurance that a result's link actually goes somewhere, **so that** I'm not routinely sent to broken pages.

**Priority:** Should
**Acceptance criteria:**
- Resource links are checked for reachability on a recurring basis, not only at the time they were added.
- A resource whose link is confirmed broken is flagged for curation review, rather than silently continuing to surface in results.

**Tasks:**
- [ ] Define a recurring link-health check across the catalog.
- [ ] Flag a resource for curator review when its link is confirmed broken, rather than leaving it live indefinitely.

---

## Story 5.4 — Flag a resource that's wrong or broken

**As a** Seeker, **I want** a quick way to report a resource as broken, mistagged, or wrong, **so that** curation gets a signal without me needing to find a separate support channel.

**Priority:** Should
**Acceptance criteria:**
- A lightweight reporting action is available from a resource's detail view.
- A report reaches the Catalog Curator in near-real-time, not only in a periodic batch review.

**Tasks:**
- [ ] Add a lightweight "report an issue with this resource" action to the detail view.
- [ ] Route a submitted report to the Catalog Curator in near-real-time.

---

## Story 5.5 — Know how current a catalog entry is

**As a** Seeker, **I want** to see when a resource was added to the catalog and when it was last verified, **so that** I can judge whether its metadata is likely to still be accurate.

**Priority:** Could
**Acceptance criteria:**
- Where the catalog tracks an added date and a last-verified date, both are shown on the detail view.
- Neither is shown for an entry with no such metadata, rather than a placeholder.

**Tasks:**
- [ ] Show a resource's added date on its detail view, where tracked.
- [ ] Show a resource's last-verified date on its detail view, where tracked.
