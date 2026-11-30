# Epic 6 — Multi-Catalog Branding & Tenant Isolation

**Priority:** Should
**Outcome:** Each catalog feels like its own product with its own identity, while running on shared infrastructure and staying operationally isolated from every other catalog. Only relevant to platforms hosting more than one distinct catalog; a single-catalog product can treat this Epic as not applicable.
**Best-practice reference:** independently branded, independently addressable storefronts/catalogs from one shared platform (marketplace and multi-tenant SaaS convention generally).

---

## Story 6.1 — Give every catalog its own visual identity

**As a** Seeker, **I want** the catalog I'm using to carry its own branding, **so that** it reads as its own product, not a generic shell with a label swapped.

**Priority:** Should
**Acceptance criteria:**
- Each catalog can show its own logo/branding.
- Each catalog can use its own accent colour and related visual tokens, applied without requiring a full rebuild/redeploy of the shared platform.

**Tasks:**
- [ ] Allow each catalog to show its own logo/branding.
- [ ] Allow each catalog to override shared theme tokens independently, without a rebuild.

---

## Story 6.2 — Give every catalog its own address

**As a** Seeker or AI Agent, **I want** each catalog reachable on its own domain, **so that** a link or a bookmark unambiguously identifies which catalog I'm looking at.

**Priority:** Could — depends on whether catalogs need to present as independent destinations, versus sub-paths of one shared domain.
**Acceptance criteria:**
- Each catalog can, where needed, answer on its own dedicated domain rather than only a shared-domain sub-path.

**Tasks:**
- [ ] Decide, per deployment, whether catalogs need dedicated domains or can live as sub-paths of a shared domain.
- [ ] Support dedicated domains per catalog where that decision calls for it.

---

## Story 6.3 — Credit the platform without crowding the catalog's own identity

**As a** Seeker, **I want** a subtle platform credit, **so that** I can find out what this product is built on if I'm curious, without it competing with the catalog's own branding.

**Priority:** Could
**Acceptance criteria:**
- A small, consistently-placed attribution is present on every catalog, including one with very few entries.

**Tasks:**
- [ ] Show a small, consistent platform credit on every catalog.

---

## Story 6.4 — Keep one catalog's problems from affecting another's

**As a** Catalog Curator, **I want** each catalog to deploy and run as its own independent unit, **so that** a traffic spike, an outage, or a bad data import on one catalog can't take another one down with it.

**Priority:** Should
**Acceptance criteria:**
- Each catalog is independently deployable and independently scaled.
- A new catalog can be added without modifying the behaviour of any existing one.
- A bulk import or data correction on one catalog cannot affect another catalog's data.

**Tasks:**
- [ ] Deploy every catalog as its own independent unit on shared infrastructure.
- [ ] Support adding a new catalog without changing any existing catalog's deployment or behaviour.
- [ ] Isolate each catalog's underlying data store from every other catalog's.
