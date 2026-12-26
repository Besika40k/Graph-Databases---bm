# Graph Databases: Final Project

A Neo4j property graph built from a real-world dataset, explored through an interactive NeoDash dashboard.

**Status (2026-12-26):** setup files written; the compose file validates, but the containers have not been started yet. The project idea, dataset and graph model are not chosen yet.

This repo is the only source of truth: with a fresh machine and a clone, everything can be rebuilt.

## Contents

| Path | What it holds |
| --- | --- |
| [docs/TASK.md](docs/TASK.md) | Full assignment, as a checklist |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Design decisions, their reasons, and open questions |
| [docs/CYPHER_NOTES.md](docs/CYPHER_NOTES.md) | Course slides summarized, plus import and dashboard patterns |
| `data/` | CSV files, visible to Neo4j as `file:///name.csv` |
| `cypher/` | Numbered scripts: constraints, import, checks, report queries |
| `dashboard/` | NeoDash dashboard exported as JSON |
| `docker-compose.yml` | Neo4j 5.26 Community with APOC, and NeoDash 2.4.11 |

## Setup on a new Windows machine

You need [Git](https://git-scm.com/) and [Docker Desktop](https://www.docker.com/products/docker-desktop/).

1. Docker Desktop needs WSL. In PowerShell **as administrator**, run this, then restart Windows:

   ```powershell
   wsl --install --no-distribution
   ```

2. Clone the repo and create the local settings file:

   ```powershell
   git clone https://github.com/Besika40k/Graph-Databases---bm.git
   cd Graph-Databases---bm
   Copy-Item .env.example .env
   ```

3. Open `.env` and set `NEO4J_PASSWORD` (at least 8 characters).

4. Start Docker Desktop, then:

   ```powershell
   docker compose up -d
   ```

| Tool | Address | Login |
| --- | --- | --- |
| Neo4j Browser | http://localhost:7474 | `neo4j` and the password from `.env` |
| NeoDash | http://localhost:5005 | Protocol `neo4j` or `bolt`, host `localhost`, port `7687`, same login |

The password is applied only when the database is first created. Editing `.env` later does not change it.

## Everyday use

Run a script (replace the file name and password):

```powershell
docker compose exec neo4j cypher-shell -u neo4j -p "<password>" -f /cypher/01_constraints.cypher
```

Stop everything and keep the data:

```powershell
docker compose down
```

`docker compose down -v` also **deletes the database**. That is safe only when the CSV, scripts and dashboard JSON are committed.

## Saving work

The dashboard is not saved to this repo automatically. After each editing session:

1. In NeoDash, save the dashboard as a file.
2. Put the JSON in `dashboard/`.
3. Commit and push it with any CSV, Cypher and decision changes.

To restore it, load that JSON file from the NeoDash sidebar.
