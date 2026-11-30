# Resource Discovery Platform — Spec

**What this is:** a product requirements spec for a resource discovery platform in general — a searchable, filterable catalog that indexes resources (which may live anywhere — external sites, files, listings, tools, media) and lets both people and AI agents find the right one quickly. It is written for product management: problems and desired outcomes stated as Epics → Stories → Tasks, not designs or code.

**What this is not:** a description of any particular codebase. This document sits above any one implementation. A team building or evolving a resource discovery product should treat it as a requirements source of truth and a benchmark — adopting Stories as they build them, tracking in their *own* engineering docs which part of their system satisfies which Story. As an implementation matures, it should move toward this spec, not the other way around.

## 1. Problem statement

Collections of resources — articles, datasets, media, tools, listings, assets — accumulate across many different source locations, each with inconsistent metadata and no shared way to search or filter across them. A seeker who wants "the thing that matches these three attributes" has no good way to ask that question across a whole collection at once, and an AI agent has no structured way to ask it at all.

A resource discovery platform exists to index such a collection and let a seeker find the right resource by keyword or by filtering on the attributes that actually matter — as fast as a modern search engine or marketplace would let them — while staying honest about where each resource actually lives and who it belongs to.

## 2. Product vision

> A seeker should be able to find the exact resource they need — by keyword, by filter, or by both at once — as quickly as the best search and marketplace experiences available today. An AI agent should be able to do the same as a structured tool call, without scraping a results page.

## 3. Who this is for (personas)

| Persona | Role | Primary need |
|---|---|---|
| **Seeker** | Anyone looking for a resource in the catalog | Find the resource that matches what they need, fast, with enough context to judge relevance before leaving the catalog. |
| **AI Agent** | A chat assistant, an MCP client, or any other software consumer | Discover the catalog's facet taxonomy, search it, and retrieve one resource's full detail, as structured tool calls. |
| **Catalog Curator** | Whoever adds, tags, corrects, and retires catalog entries | Keep the catalog accurate, well-tagged, and free of dead links, without needing engineering involvement for routine changes. |
| **Product Analyst** | Whoever measures usage and prioritizes improvements | Understand what's being searched for, filtered on, and found (or not found). |
| **Source Location** *(context only — not a direct user)* | The external site, repository, or system a resource actually lives at | Not a user of the product, but every Story involving attribution/licensing exists so the catalog stays honest about where a resource actually comes from. |

## 4. Scope

**In scope:** everything a seeker or an AI agent experiences when searching, filtering, or inspecting catalog entries, plus the curation and operational capabilities needed to keep the catalog accurate over time.

**Explicit non-goals, by default:**
- Hosting the resources themselves — this product indexes and links out to resources; it is not a replacement for wherever they actually live.
- Payments, licensing enforcement, or any transaction around a resource — the catalog may *display* licensing/usage terms (Epic 5) but does not enforce or sell them.
- Personalized recommendations, saved searches, or user accounts — this spec assumes an anonymous, stateless seeker by default.
- Unifying search across unrelated, independently-branded catalogs by default (see Epic 6) — a legitimate need in some products, but a separate initiative decision, not a baseline requirement.

## 5. How to read this spec

Each file under [`epics/`](epics/) is one **Epic**: a problem + desired outcome, broken into **Stories** (`As a <persona>, I want <goal>, so that <benefit>`) with acceptance criteria, each broken into **Tasks** — atomic, checklist-tracked requirements.

**Priority** is tracked at Epic, Story, and Task level, using MoSCoW:

| Priority | Meaning |
|---|---|
| **Must** | Required for the product to function as a credible resource discovery platform at all. |
| **Should** | Strongly expected by current best practice; its absence is a real, visible gap. |
| **Could** | Valuable, but situational — depends on the catalog's domain, audience, or scale. |
| **Won't (for now)** | Explicitly out of scope, with a stated reason. |

Tasks are written as requirement checklists (`- [ ]`), not progress trackers — a team adopting a Story checks off its Tasks as *their own* implementation satisfies them, in their own tooling, not in this document.

## 6. Best practice sources cross-checked

| Source | What it contributes here |
|---|---|
| **General web search** (Google Search's query box + results page pattern) | A single, uncluttered search entry point; result cards that show source, title, and a judgeable preview before clicking through; graceful zero-result handling. |
| **Faceted e-commerce & marketplace search** (Amazon, eBay, and comparable filter-sidebar conventions) | Live facet counts that update with the current filter set; counts computed against every *other* active filter so a facet's own alternatives never disappear; multi-select filters; clear-all. |
| **Instant-search tooling** (Algolia and comparable as-you-type search conventions) | Fast, relevance-ranked results; search that tolerates partial/prefix input. |
| **Digital library & discovery aggregators** (library catalogs/OPACs, and metadata-rich aggregators such as DPLA, Europeana) | Resource records with explicit source attribution, external "visit the original" links, and structured metadata fields distinct from free-text description. |
| **AI-agent access standards** (MCP and comparable agent-tool protocols, `.well-known` discovery manifests) | A catalog's facet taxonomy, search, and per-resource detail exposed as callable tools, not just a human-facing results page. |

## 7. Epic index

| # | Epic | Priority | Outcome |
|---|---|---|---|
| 1 | [Search & Query Relevance](epics/01-search-and-query-relevance.md) | Must | A seeker finds the right resource by typing roughly what they mean, ranked by relevance. |
| 2 | [Faceted Browse & Filtering](epics/02-faceted-browse-and-filtering.md) | Must | A seeker narrows a large catalog down by the attributes that actually matter, without ever hitting a dead end. |
| 3 | [Resource Results & Detail Presentation](epics/03-resource-results-and-detail-presentation.md) | Must | A seeker can judge relevance before clicking through, and get full detail on one resource without losing their place. |
| 4 | [AI & Agent-Native Access](epics/04-ai-agent-native-access.md) | Should | Any AI agent can discover the catalog's taxonomy, search it, and retrieve one resource's detail as structured tool calls. |
| 5 | [Trust, Provenance & Resource Quality](epics/05-trust-provenance-resource-quality.md) | Must | Every resource is honestly attributed, and the catalog doesn't quietly accumulate dead links or stale entries. |
| 6 | [Multi-Catalog Branding & Tenant Isolation](epics/06-multi-catalog-branding-tenant-isolation.md) | Should | Each catalog feels like its own product, safely isolated from every other catalog on the same platform. |
| 7 | [Accessibility & Inclusive Design](epics/07-accessibility-inclusive-design.md) | Must | Every seeker, including those using assistive technology, can search and filter the catalog. |
| 8 | [Analytics, Feedback & Continuous Improvement](epics/08-analytics-feedback-continuous-improvement.md) | Should | The team knows what's being searched for, found, and missed, without guessing. |
| 9 | [Platform Reliability & Findability](epics/09-platform-reliability-and-findability.md) | Must | The catalog stays fast, findable by search engines, and degrades gracefully. |
| 10 | [Resource Curation & Catalog Lifecycle](epics/10-resource-curation-and-catalog-lifecycle.md) | Should | Resources can be added, corrected, and retired safely, with a record of who's responsible for each one. |

## 8. Using this spec against a real implementation

This document intentionally says nothing about any specific codebase. A team adopting it should:

1. Keep a separate engineering map (architecture doc, README) that cross-references which part of their system satisfies which Story — kept out of this document so the requirement and the implementation detail don't blend.
2. Treat an unmet **Must** as a defect, an unmet **Should** as a prioritized gap, and an unmet **Could** as a backlog candidate — not all gaps are equally urgent.
3. Revisit this spec's priorities periodically; what's a **Could** for a small catalog (e.g. hierarchical classification facets, Epic 2) may be a **Must** for a large one.
