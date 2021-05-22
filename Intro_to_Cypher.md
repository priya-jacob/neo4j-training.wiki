Welcome to the neo4j-training wiki!

# Day 1 - Introduction to Cypher

## Cypher Nomenclature - MATCH & RETURN

//return all Person nodes

`MATCH (n:Person)`

`RETURN n`

//filter by property

`MATCH (n:Person {born:1970})`

`RETURN n`

//filter by properties

`MATCH (m:Movie {released:2003, tagline:'Free your mind'})`

`RETURN m`

//return properties with aliases

`MATCH (m:Movie {released:2003})`

`RETURN m.title AS title, m.tagline AS tagline`

## Cypher Nomenclature - Relationships

//query a pattern

`MATCH (n:Person)-[:ACTED_IN]->(:Movie {title:'The Matrix'})`

`RETURN n.name AS actor`

//query a pattern

`MATCH (n:Person)-[:ACTED_IN|DIRECTED]->(:Movie {title:'The Matrix'})`

`RETURN n.name AS name`

//query a pattern

`MATCH (:Person {name:'Tom Hanks'})-[:ACTED_IN]->(m:Movie)`

`RETURN m.title AS movie, m.released AS released`

//query a pattern

`MATCH (:Person {name:'Tom Hanks'})-[:ACTED_IN|DIRECTED]->(m:Movie)`

`RETURN m.title AS movie, m.released AS released`

//query anonymous relationships

`MATCH (n:Person)--(:Movie {title:'The Matrix'})`

`RETURN n.name AS name`

//query anonymous relationships

`MATCH (n:Person)-[]-(:Movie {title:'The Matrix'})`

`RETURN n.name AS name`

//query anonymous relationships

`MATCH (:Person {name:'Tom Hanks'})-->(m:Movie)`

`RETURN m.title AS movie, m.released AS released`

//query anonymous relationships

`MATCH (:Movie {title:'The Matrix'})<--(n:Person)`

`RETURN n.name AS name`

//query anonymous nodes

`MATCH (n)-->(:Movie {title:'The Matrix'})`

`RETURN n.name AS name, LABELS(n) AS role`

//query anonymous relationships

`MATCH (n:Person)-[r]->(:Movie {title:'The Matrix'})`

`RETURN n.name AS name, TYPE(r) AS role`

//query relationship properties

`MATCH (n:Person)-[r:REVIEWED]->(:Movie {title:'The Replacements'})`

`RETURN n.name AS name, r.rating AS rating, r.summary AS summary`

`ORDER BY rating DESC`

//query relationship properties

`MATCH (n:Person)-[r:REVIEWED]->(m:Movie)`

`WHERE m.title = 'The Replacements' AND r.rating >= 75`

`RETURN n.name AS name, r.rating AS rating, r.summary AS summary`

`ORDER BY rating DESC`

`LIMIT 25`

## Cypher Nomenclature - more filtering with WHERE

//filter using operators and predicates

`MATCH (n:Person)-[:ACTED_IN]->(m:Movie)`

`WHERE m.released = 2007 OR m.released = 2009`

`RETURN n.name AS actor, m.title AS movie`

//filter using operators and predicates

`MATCH (n:Person)-[:ACTED_IN]->(m:Movie)`

`WHERE 2007 <= m.released <= 2009`

`RETURN n.name AS actor, m.title AS movie`

//filter using operators and predicates

`MATCH (n:Person)-[:ACTED_IN]->(m:Movie)`

`WHERE m.released IN [2007, 2009]`

`RETURN n.name AS actor, m.title AS movie`

//filter on property existence

`MATCH (m:Movie)`

`WHERE EXISTS(m.tagline)`

`RETURN COUNT(m)`

//… and now for some fun with patterns using Cypher

`MATCH (a:Person)-[:ACTED_IN]->(m:Movie)<-[:ACTED_IN]-(b:Person)`

`WHERE m.released = 2000`

`RETURN a.name AS actor, b.name AS coactor, m.title AS movie`

`ORDER BY movie`

//… and now for some fun with patterns using Cypher

`MATCH (a:Person)-[:ACTED_IN]->(m:Movie),`

`(b:Person)-[:ACTED_IN]->(m)`

`WHERE m.released = 2000`

`RETURN a.name AS actor, b.name AS coactor, m.title AS movie`

`ORDER BY movie`

//… and now for some fun with patterns using Cypher

`MATCH (a:Person)-[:ACTED_IN]->(m:Movie)`

`WHERE m.released = 2000`

`MATCH (b:Person)-[:ACTED_IN]->(m)`

`WHERE a <> b //why is this required?`

`RETURN a.name AS actor, b.name AS coactor, m.title AS movie`

`ORDER BY movie`

> … so, if there’s one thing you must remember, let it be this

> **Neo4j does not traverse a Relationship twice in the same pattern**

> which is also why, this will return you nothing

`MATCH (a:Person)-[:ACTED_IN]->(m:Movie),`

`(b:Person)-[:ACTED_IN]->(m), (a)-[:ACTED_IN]->(m)`

`WHERE m.released = 2000`

`RETURN a.name AS actor, b.name AS coactor, m.title AS movie`

`ORDER BY movie`

> but this will (they being independent MATCH patterns, which is also why you must ensure node uniqueness)

`MATCH (a:Person)-[:ACTED_IN]->(m:Movie)`

`WHERE m.released = 2000`

`MATCH (b:Person)-[:ACTED_IN]->(m)`

`WHERE a <> b //and now you know why`

`RETURN a.name AS actor, b.name AS coactor, m.title AS movie`

`ORDER BY movie`

