# Design decisions

Newest at the bottom. Record what was decided and **why**, because the reasons are what the presentation will ask about.

## Decided

### 1. Neo4j 5.26 Community, pinned (2026-12-26)

5.26 is the long-term support line of Neo4j 5 and still receives patches. NeoDash 2.4 was built in the Neo4j 5 era, so this is a safer match than the newer 2026.x releases. Community is free.

**Consequence:** uniqueness constraints and all index types are available. Existence, property type and node key constraints are Enterprise only, so the import script must validate those itself.

### 2. NeoDash 2.4.11, self-hosted in Docker (2026-12-26)

The task asks for NeoDash. Its README says the project is no longer maintained, and the public site `neodash.graphapp.io` returned 403 when checked on 2026-12-26. Running a pinned image locally removes the dependency on that site for the live demo.

### 3. Everything is rebuildable from git (2026-12-26)

An earlier version of this project was lost. The database volume is therefore disposable: CSV, Cypher scripts and the dashboard JSON in this repo are the source of truth.

### 4. Course slides stay out of the repo (2026-12-26)

The repo is public and the slides belong to the lecturer. [CYPHER_NOTES.md](CYPHER_NOTES.md) summarizes them instead.

## Open

- [ ] Project idea and the questions the dashboard answers
- [ ] Dataset: source URL, licence, row count, columns
- [ ] Graph model: labels, relationship types, properties, unique IDs
- [ ] Dashboard pages, reports and parameters
- [ ] Whether to add the Graph Data Science plugin for centrality/community reports
