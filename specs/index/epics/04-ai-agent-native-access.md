# Epic 4 — AI & Agent-Native Access

**Priority:** Should
**Outcome:** Any AI agent — a chat assistant, an MCP client, a search-engine crawler — can discover the catalog's taxonomy, search it, and retrieve one resource's full detail as structured tool calls, without scraping a results page.
**Best-practice reference:** remote agent-callable tool servers (MCP and comparable protocols) exposing the same capabilities a human has, as structured calls; `.well-known` discovery manifests (agent-resource-discovery conventions); content negotiation for plain, structured text (the emerging "markdown/plain-text for agents" convention).

---

## Story 4.1 — Let an agent discover the catalog's taxonomy

**As an** AI Agent, **I want** a tool that returns the catalog's full facet taxonomy — every attribute category and its possible values, with counts — **so that** I know what's filterable before I try to search.

**Priority:** Should
**Acceptance criteria:**
- A callable tool returns every facet category, its values, and how many resources carry each value.
- Each value comes back with the exact identifier an agent would need to use it as a filter in a subsequent search call.

**Tasks:**
- [ ] Expose a tool returning the full facet taxonomy with per-value counts.
- [ ] Return each value's exact filter identifier alongside its display label.

---

## Story 4.2 — Let an agent retrieve one resource's full detail

**As an** AI Agent, **I want** a tool that returns one resource's complete detail by its identifier, **so that** I can cite or summarise a specific resource without re-running a search.

**Priority:** Should
**Acceptance criteria:**
- A callable tool returns a resource's title, description, source location, and every attribute it's tagged with, given its identifier.
- A request for a non-existent identifier returns a clear error, not a silent empty result.

**Tasks:**
- [ ] Expose a tool returning one resource's full detail by identifier.
- [ ] Return a clear error for a non-existent identifier.

---

## Story 4.3 — Let an agent search exactly like a human would

**As an** AI Agent, **I want** a search tool that accepts both a keyword query and the same filters a human would use, **so that** I can find relevant resources the same way a seeker would, without a browser.

**Priority:** Should
**Acceptance criteria:**
- The agent-facing search tool accepts a keyword query, zero or more facet filters, or both together.
- Results come back as plain readable text (identifier, title, preview, source) rather than a UI-specific format.
- A zero-result call returns an explicit "nothing found" message, consistent with the on-site empty state (Epic 1).

**Tasks:**
- [ ] Expose search as a callable tool accepting a keyword query and/or facet filters.
- [ ] Return results as plain readable text with each resource's identifier, title, preview, and source.
- [ ] Return an explicit "nothing found" message on a zero-result call.

---

## Story 4.4 — Be found by agents and registries without being told the URL

**As an** AI Agent or agent registry, **I want** standards-based discovery metadata at well-known locations, **so that** I can find out this catalog exposes agent-facing tools, what they do, and how to reach them.

**Priority:** Should
**Acceptance criteria:**
- A machine-readable description of the agent-facing tool server (name, transport, tools) is published at a well-known location.
- A crawling policy explicitly addresses AI/agent crawlers.

**Tasks:**
- [ ] Publish a machine-readable description of the agent-facing tool server at a well-known location.
- [ ] Publish a crawling policy that explicitly addresses AI/agent crawlers.

---

## Story 4.5 — Hand a resource straight to my AI assistant

**As a** Seeker, **I want** to hand a resource I've found to an AI assistant in one click, **so that** I can ask follow-up questions about it without manually copying details.

**Priority:** Could
**Acceptance criteria:**
- A discoverable action on a resource's detail view hands an AI assistant enough information (at minimum, a stable link to the resource's detail) to answer questions about it.

**Tasks:**
- [ ] Add a discoverable "ask an assistant about this" action to the resource detail view.
- [ ] Ensure it hands the assistant a stable, fetchable reference to the resource, not just unstructured text.
