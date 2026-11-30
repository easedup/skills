# Epic 1 — Search & Query Relevance

**Priority:** Must
**Outcome:** A seeker finds the right resource by typing roughly what they mean, ranked by relevance, from a single uncluttered entry point.
**Best-practice reference:** a single search box as the primary entry point (general web search); relevance ranking and tolerance for imprecise input (instant-search tooling such as Algolia and comparable conventions); graceful zero-result handling (general web search).

---

## Story 1.1 — Search from a single entry point

**As a** Seeker, **I want** one obvious place to type what I'm looking for, **so that** I don't have to learn a query syntax or hunt for the right field to search in.

**Priority:** Must
**Acceptance criteria:**
- A single search input is the primary call to action on the catalog's entry point.
- Submitting a query takes me to a results view, not just a filtered version of the same page with no clear "you searched for X" context.

**Tasks:**
- [ ] Make a single search input the primary call to action on the catalog's entry point.
- [ ] Show the active query clearly on the results view.

---

## Story 1.2 — Get results even with imprecise input

**As a** Seeker, **I want** search to still find relevant resources if I only type part of a word or get it slightly wrong, **so that** I'm not forced to know the exact term the catalog uses.

**Priority:** Must
**Acceptance criteria:**
- A partial word matches resources containing a word that starts with it.
- Multiple words in a query are treated as "all of these should match," not misread as literal search-operator syntax if the seeker happens to type something that looks like one.

**Tasks:**
- [ ] Support partial/prefix matching on search terms.
- [ ] Treat multi-word queries as a conjunction of terms, with input sanitised so stray punctuation or operator-like characters never produce a query error.

---

## Story 1.3 — Get the most relevant resources first

**As a** Seeker, **I want** results ranked by how well they match my query, **so that** the resource I actually want appears near the top instead of buried in an arbitrarily-ordered list.

**Priority:** Must
**Acceptance criteria:**
- When a query is present, results are ordered by relevance to that query.
- When no query is present (pure browsing/filtering), results fall back to a stable, predictable order (e.g. alphabetical by title).

**Tasks:**
- [ ] Rank results by relevance when a query is present.
- [ ] Fall back to a stable, predictable sort order when no query is present.

---

## Story 1.4 — Browse without searching

**As a** Seeker, **I want** to see the whole catalog (or a filtered slice of it) without typing a query at all, **so that** I can explore when I don't know exactly what to search for yet.

**Priority:** Must
**Acceptance criteria:**
- A seeker can reach a full results view with an empty query, combined with zero or more filters.
- This behaves identically to a keyword search with no matching terms removed — i.e. filtering works the same whether or not a query is present.

**Tasks:**
- [ ] Support reaching the results view with an empty query.
- [ ] Ensure filters apply identically whether or not a query is present.

---

## Story 1.5 — Get something useful when nothing matches

**As a** Seeker, **I want** a clear message when my query and filters together match nothing, **so that** I know to broaden my search rather than assume the catalog is broken or empty.

**Priority:** Must
**Acceptance criteria:**
- A zero-result state is explicit and distinct from a loading or error state.
- The zero-result state suggests a next step (e.g. remove a filter, try different terms).

**Tasks:**
- [ ] Show an explicit, distinct message when a query and filter combination returns nothing.
- [ ] Suggest a concrete next step in that message.
