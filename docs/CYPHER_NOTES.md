# Cypher notes

Summary of the course slides ("Introduction to Cypher", parts 1 and 2, and "Indexing and constraints in Cypher"), plus the import and dashboard patterns this project needs.

## Reading

```cypher
MATCH (n) RETURN n LIMIT 25;                                     // sample the graph
MATCH (n:Movie|Person) RETURN n.name AS name, n.title AS title;  // either label
MATCH (:Person {name: 'Joel Silver'})--(m) RETURN m.title;       // any direction
MATCH (:Person {name: 'Joel Silver'})-->(m) RETURN m.title;      // outgoing only
MATCH (:Person {name: 'Keanu Reeves'})-[r]->(m) RETURN type(r);  // relationship type
MATCH (:Movie {title: 'The Matrix'})<-[r:ACTED_IN|DIRECTED]-(p) RETURN p.name, r.roles;

// Two hops: directors of the movies Keanu acted in
MATCH (:Person {name: 'Keanu Reeves'})-[:ACTED_IN]->(m)<-[:DIRECTED]-(d)
RETURN m.title, d.name;
```

Following a relationship in the wrong direction gives no error, only zero rows.

## Writing

```cypher
CREATE (k:Person {name: 'Keanu Reeves', born: 1964})
CREATE (m:Movie {title: 'The Matrix'})
CREATE (k)-[:ACTED_IN {roles: ['Neo']}]->(m);

MATCH (p:Person {name: 'Jennifer'}) SET p.birthdate = date('1980-01-01');
MATCH (p:Person {name: 'Jennifer'}) REMOVE p.birthdate;   // same as SET ... = null
MATCH (:Person {name: 'Jennifer'})-[r:IS_FRIENDS_WITH]->(:Person {name: 'Mark'}) DELETE r;
MATCH (m:Person {name: 'Mark'}) DETACH DELETE m;          // node and its relationships
```

Plain `DELETE` fails on a node that still has relationships.

## MERGE

`MERGE` matches the **whole pattern** or creates the whole pattern. Merge the nodes first, then the relationship, or existing nodes can be duplicated:

```cypher
MERGE (j:Person {name: 'Jennifer'})
MERGE (m:Person {name: 'Mark'})
MERGE (j)-[r:IS_FRIENDS_WITH]->(m)
  ON CREATE SET r.since = date('2018-03-01')
  ON MATCH SET r.updated = date();
```

## WITH and UNION

`WITH` passes results to the next step. Filtering after it works like SQL's `HAVING`:

```cypher
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WITH p, count(*) AS appearances, collect(m.title) AS movies
WHERE appearances > 1
RETURN p.name, appearances, movies;
```

Every non-aggregated expression in `WITH` or `RETURN` becomes a grouping key. Use `collect(DISTINCT x)` when duplicates are not wanted.

`UNION` needs identical column names in both halves and removes duplicate rows. `UNION ALL` keeps them.

Next lab topic: [subqueries](https://neo4j.com/docs/getting-started/cypher-intro/subqueries/).

## Indexes

| Type | Use for |
| --- | --- |
| Range (default) | Equality, ranges, sorting and prefix searches. Can cover several properties. |
| Text | String `CONTAINS` and `ENDS WITH` |
| Point | Spatial distance and bounding box queries |
| Lookup | Finding nodes by label or relationships by type. Exists by default. |
| Full-text | Tokenized search with relevance ranking, called through a procedure |

The slides describe lookup indexes as indexing property values and text indexes as full-text search. The table above follows Neo4j's actual behaviour.

```cypher
CREATE INDEX person_name IF NOT EXISTS FOR (n:Person) ON (n.name);
CREATE INDEX person_name_born IF NOT EXISTS FOR (n:Person) ON (n.name, n.born);
CREATE INDEX acted_in_roles IF NOT EXISTS FOR ()-[r:ACTED_IN]-() ON (r.roles);
CREATE TEXT INDEX person_twitter IF NOT EXISTS FOR (n:Person) ON (n.twitter);
CREATE POINT INDEX place_location IF NOT EXISTS FOR (n:Place) ON (n.location);

SHOW INDEXES;
DROP INDEX person_name IF EXISTS;
```

## Constraints

| Constraint | Requirement clause | Community |
| --- | --- | --- |
| Unique (node or relationship) | `REQUIRE n.id IS UNIQUE` | Yes |
| Existence | `REQUIRE n.id IS NOT NULL` | No |
| Property type | `REQUIRE n.id IS :: INTEGER` | No |
| Key (unique and present) | `REQUIRE n.id IS NODE KEY` | No |

```cypher
CREATE CONSTRAINT person_id IF NOT EXISTS FOR (p:Person) REQUIRE p.id IS UNIQUE;
SHOW CONSTRAINTS;
DROP CONSTRAINT person_id IF EXISTS;
```

A uniqueness constraint creates its own range index, so do not add a second one on the same property.

## Importing CSV

Not on the slides, but required by the task. `LOAD CSV` reads every field as a string, so convert explicitly. Names here are placeholders:

```cypher
LOAD CSV WITH HEADERS FROM 'file:///example.csv' AS row
WITH row WHERE row.customer_id IS NOT NULL AND row.product_id IS NOT NULL
MERGE (c:Customer {id: toInteger(row.customer_id)})
  ON CREATE SET c.name = trim(row.customer_name)
MERGE (p:Product {id: toInteger(row.product_id)})
  ON CREATE SET p.price = toFloat(row.price)
MERGE (c)-[r:BOUGHT {orderId: row.order_id}]->(p)
  SET r.quantity = toInteger(row.quantity), r.date = date(row.order_date);
```

- `date()` expects ISO format (`2026-12-26`).
- `toInteger()` and `toFloat()` return `null` for text they cannot parse, so check for nulls after importing.
- `MERGE` on a null property fails, which is why the filter comes first.

## NeoDash parameters

Parameter selectors set variables that start with `$neodash_`. This version shows everything while the selector is empty:

```cypher
MATCH (c:Customer)-[r:BOUGHT]->(p:Product)
WHERE $neodash_product_name IS NULL
   OR $neodash_product_name = ''
   OR p.name = $neodash_product_name
RETURN c.name AS customer, sum(r.quantity) AS items
ORDER BY items DESC;
```

NeoDash limits the rows each report type displays, so aggregate in Cypher instead of returning raw rows.
