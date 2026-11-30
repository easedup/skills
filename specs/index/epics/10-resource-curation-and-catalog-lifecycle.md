# Epic 10 — Resource Curation & Catalog Lifecycle

**Priority:** Should
**Outcome:** Resources can be added, corrected, and retired safely, with a record of who's responsible for each one — the ongoing curation work that keeps a catalog trustworthy after its initial launch.
**Best-practice reference:** defined content/data ownership and recurring data-quality maintenance (general catalog and data-curation practice); bulk ingestion from external sources as a recurring, auditable process rather than a one-off import (common pattern behind any aggregator-style catalog, e.g. library/discovery aggregators that ingest from many contributing institutions).

---

## Story 10.1 — Add a resource to the catalog

**As a** Catalog Curator, **I want** to add a new resource — its title, description, source location, and attribute tags — without needing engineering involvement, **so that** the catalog can grow at the pace content becomes available, not at the pace of a deployment cycle.

**Priority:** Should
**Acceptance criteria:**
- A resource can be added with its core fields (title, description, source location) and tagged against the facet taxonomy, without a code change.
- A newly-added resource is searchable and filterable as soon as it's added, not after a delayed rebuild.

**Tasks:**
- [ ] Support adding a resource's core fields and facet tags without a code change.
- [ ] Make a newly-added resource immediately searchable and filterable.

---

## Story 10.2 — Tag a resource consistently

**As a** Catalog Curator, **I want** to tag a resource against the existing facet taxonomy rather than invent a new, slightly different value each time, **so that** the facet sidebar (Epic 2) stays clean instead of accumulating near-duplicate options.

**Priority:** Should
**Acceptance criteria:**
- Tagging a resource offers the existing set of values for each facet category, rather than requiring free-text entry that could introduce near-duplicates.
- Adding a genuinely new facet value is still possible, but is a deliberate action, not an accidental side effect of a typo.

**Tasks:**
- [ ] Offer existing facet values when tagging a resource, rather than defaulting to free text.
- [ ] Make adding a new facet value a deliberate, distinct action from selecting an existing one.

---

## Story 10.3 — Correct or retire a resource

**As a** Catalog Curator, **I want** to edit a resource's metadata or remove it entirely, **so that** I can act on a quality issue (Epic 5) — a dead link, wrong tags, outdated description — as soon as it's found.

**Priority:** Should
**Acceptance criteria:**
- Any field or tag on an existing resource can be corrected without a code change.
- A resource can be removed (or marked unavailable, if the catalog wants to preserve a record of it rather than delete it outright) without affecting any other resource.

**Tasks:**
- [ ] Support editing any field or tag on an existing resource without a code change.
- [ ] Support removing or marking a resource unavailable without affecting other resources.

---

## Story 10.4 — Bring in resources in bulk from an external source

**As a** Catalog Curator, **I want** to ingest a batch of resources from an external source on a recurring basis, **so that** the catalog can track a large upstream collection without every single resource being added by hand.

**Priority:** Could — depends on whether the catalog has a large external source to synchronise with, versus being manually curated from the start.
**Acceptance criteria:**
- A bulk import can create, update, and (where appropriate) retire resources based on an external source's current state.
- A bulk import is auditable — it's possible to tell what changed as a result of a given import run.

**Tasks:**
- [ ] Support a bulk import process that creates, updates, and retires resources from an external source.
- [ ] Make each bulk import run's changes auditable after the fact.

---

## Story 10.5 — Know who's responsible for a resource

**As a** Catalog Curator, **I want** every resource (or at least every facet category / collection) to have a clearly assigned owner, **so that** a quality report (Epic 5) or an issue report always has somewhere to go.

**Priority:** Could
**Acceptance criteria:**
- Ownership is assigned at whatever granularity is practical for the catalog's scale (per resource, per collection, or per facet category).
- Ownership can be reassigned without losing the resource's history.

**Tasks:**
- [ ] Define the practical granularity for ownership assignment in this catalog (per resource, per collection, per category).
- [ ] Support reassigning ownership without losing a resource's existing history.
