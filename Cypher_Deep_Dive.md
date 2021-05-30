# Cypher Deep Dive

## Lists

`RETURN [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] AS list`

`RETURN range(0, 10)[3]`

`RETURN range(0, 10)[-3]`

`RETURN range(0, 10)[0..3]`

`RETURN range(0, 10)[0..-5]`

`RETURN range(0, 10)[-5..]`

`RETURN range(0, 10)[15]`

`RETURN range(0, 10)[5..15]`

`RETURN size(range(0, 10)[0..3])`

## List Comprehension

`RETURN [ x IN range(0,10) WHERE x % 2 = 0 ] AS result`

`RETURN [ x IN range(0,10) WHERE x % 2 = 0 | x^3 ] AS result`

//filter on ‘Actor’ roles

`MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)`

`WHERE [x IN r.roles WHERE toLower(x) STARTS WITH 'dr. ']`

`RETURN p.name, r.roles, m.title`

## Aggregation

//fetch top 5 actors by number of movies

`MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)`

`RETURN p.name AS actor, COUNT(m) AS noOfMovies, COLLECT(m.title) AS movieList`

`ORDER BY noOfMovies DESC`

`LIMIT 5`

## Query Chaining

//fetch 5 recent movies released since 2000 and beyond and their actors

`MATCH (m:Movie)`

`WHERE m.released >= 2000`

`WITH m`

`ORDER BY m.released DESC`

`LIMIT 5`

`MATCH (p:Person)-[:ACTED_IN]->(m)`

`RETURN m.released, m.title, COLLECT(p.name) AS actors`

//fetch top 5 actors having acted in more than five movies

`MATCH (p:Person)-[r:ACTED_IN]->(m:Movie)`

`WITH p, COUNT(m) AS noOfMovies, COLLECT(m.title) AS movieList`

`WHERE noOfMovies > 5`

`RETURN p.name AS actor, noOfMovies, movieList`

`ORDER BY noOfMovies DESC`

`LIMIT 5`

## COLLECT + UNWIND

`MATCH (a:Person)-[:ACTED_IN]->(m:Movie {title:'Cast Away'})`

`WITH m, COLLECT(a) AS actors`

`OPTIONAL MATCH (d:Person)-[:DIRECTED]->(m)`

`WITH m, actors, COLLECT(d) AS directors`

`OPTIONAL MATCH (p:Person)-[:PRODUCED]->(m)`

`WITH actors, directors, COLLECT(p) AS producers`

`WITH actors + directors + producers AS cast`

`UNWIND cast AS person`

`RETURN DISTINCT person.name AS cast`

## COLLECT + UNWIND

`MATCH (m:Movie)<-[a:ACTED_IN]-(p:Person)`

`WITH m, collect(p) AS actors, avg(m.released - p.born) AS averageAgeInMovie`

`UNWIND actors AS actor`

`RETURN m.title, actor.name, date().year - actor.born AS actorCurrentAge,  `

`m.released - actor.born - averageAgeInMovie AS ageGapInMovie, averageAgeInMovie`

## The Bacon Number

//finding the Bacon number for Actors in our Movie Database

`MATCH (kevin:Person {name:"Kevin Bacon"})`

`MATCH (oth:Person)`

`WHERE kevin <> oth AND EXISTS((oth)-[:ACTED_IN]->())`

`WITH kevin, oth, shortestPath((kevin)-[*]-(oth)) AS path`

`WITH kevin, oth, length(path) AS hops`

`ORDER BY hops ASC`

`RETURN hops/2 AS baconNumber, COLLECT(oth.name) AS connections`

## LinkedIn for Kevin Bacon

//Kevin Bacon's connections by levels

`MATCH (kevin:Person {name:"Kevin Bacon"})`

`MATCH (oth:Person)`

`WHERE kevin <> oth AND EXISTS((oth)-[:ACTED_IN]->())`

`WITH kevin, oth, shortestPath((kevin)-[*]-(oth)) AS path`

`WITH kevin, oth, length(path) AS hops,`

`[x IN NODES(path) WHERE x <> kevin AND x <> oth AND`

`LABELS(x)=['Person']|x] AS mutualConnections`

`WITH kevin, oth, hops, size(mutualConnections) AS mutualConnections`

`ORDER BY mutualConnections ASC`

`RETURN mutualConnections+1 AS level, COLLECT(oth.name) AS connections`

//Kevin Bacon's connections by levels and their mutual connections

`MATCH (kevin:Person {name:"Kevin Bacon"})`

`MATCH (oth:Person)`

`WHERE kevin <> oth AND EXISTS((oth)-[:ACTED_IN]->())`

`WITH kevin, oth, shortestPath((kevin)-[*]-(oth)) AS path`

`WITH kevin, oth, length(path) AS hops,`

`[x IN NODES(path) WHERE x <> kevin AND x <> oth AND`

`LABELS(x)=['Person']|x] AS mutualConnections`

`WITH kevin, oth, hops, size(mutualConnections) AS sizeMutualConnections, mutualConnections`

`ORDER BY sizeMutualConnections ASC`

`RETURN sizeMutualConnections+1 AS level, COLLECT(oth.name) AS connections,`

`[y IN mutualConnections | y.name] AS mutualConnections`

## Pattern Comprehension

//Find  me  Persons  who’ve  either  acted  in  or  directed  a  Movie

//Does  this  do  the  job?  Do  you  see  the  flaw?

`MATCH (p:Person)-[:ACTED_IN]->(m:Movie)`

`WITH p, COUNT(m) AS acts`

`MATCH (p)-[:DIRECTED]->(m:Movie)`

`RETURN p.name AS person, acts, COUNT(m) AS directs`

//better, neater?

``MATCH (p:Person)``

``RETURN p.name AS person, ``

``size([(p)-[:ACTED_IN]->(m:Movie) | m]) AS acts, ``

``size([(p)-[:DIRECTED]->(m:Movie) | m]) AS directs``

//yes, this works too, but please don't go down this path

`MATCH (p:Person)`

`OPTIONAL MATCH (p)-[:ACTED_IN]->(m:Movie)`

`WITH p, COUNT(m) AS acts`

`OPTIONAL MATCH (p)-[:DIRECTED]->(m:Movie)`

`RETURN p.name AS person, acts, COUNT(m) AS directs`

## Pattern Comprehension

//another example

`MATCH (tom:Person {name:'Tom Hanks'})-[:ACTED_IN]->(m:Movie)`

`WITH m, [(coactor)-[:ACTED_IN]->(m) WHERE coactor <> tom|coactor] AS coactors`

`WHERE SIZE(coactors) > 0`

`RETURN m.title AS movie, [x IN coactors|x.name] AS coactors`

`ORDER BY m.released DESC`

## Map Projection (+ Pattern Comprehension)

//fetch movies along with their actors/directors/producers/script writers and associated top 5 reviews

`MATCH (m:Movie)`

`WHERE EXISTS(()-[:REVIEWED]->(m))`

`RETURN`

`m { .title,`

`.released,`

`actors: [(a:Person)-[:ACTED_IN]->(m)| a.name],`

`directors: [(d:Person)-[:DIRECTED]->(m)| d.name],`

`producers: [(p:Person)-[:PRODUCED]->(m)| p.name],`

`script: [(s:Person)-[:WROTE]->(m)| s.name],`

`reviews:`

`apoc.coll.sortMaps([(:Person)-[r:REVIEWED]->(m)| r {.rating,`

`.summary}], "rating")[..5]`

`}`

`LIMIT 5`

## Sub-queries

`MATCH (m:Movie)`

`CALL {`

`WITH m`

`MATCH (m)<-[:ACTED_IN]-(a:Person)`

`WITH a ORDER BY a.name DESC LIMIT 10`

`RETURN COLLECT(a {.name}) AS actors`

`}`

`RETURN m { .title, actors: actors }`

## Performance Tuning

`PROFILE`

`MATCH (m:Movie {title:'The Matrix'})`

`MATCH (d:Person)-[:DIRECTED]->(m)`

`MATCH (a:Person)-[:ACTED_IN]->(m)`

`RETURN m.title AS movie,`

`COLLECT(DISTINCT a.name) AS actors,`

`COLLECT(DISTINCT d.name) AS directors`

//early collection

`PROFILE`

`MATCH (m:Movie {title:'The Matrix'})`

`MATCH (d:Person)-[:DIRECTED]->(m)`

`WITH m,`

`COLLECT(d.name) AS directors`

`MATCH (a:Person)-[:ACTED_IN]->(m)`

`RETURN m.title AS movie, directors, COLLECT(a.name) AS actors`

//using pattern comprehension

`PROFILE`

`MATCH (m:Movie {title:'The Matrix'})`

`RETURN m.title AS movie,`

`[(d:Person)-[:DIRECTED]->(m) | d.name] AS directors,`

`[(a:Person)-[:ACTED_IN]->(m) | a.name] AS actors`

//filter early on

`MATCH (m:Movie)`

`WITH m`

`ORDER BY m.released DESC`

`LIMIT 10`

`MATCH (a:Person)-[:ACTED_IN]->(m)`

`WITH m, COLLECT(a.name) AS`

`actors`

`RETURN m.title AS movie, actors`

//label scans are expensive

`PROFILE`

`MATCH (m:Movie {title:'The Matrix'})`

`RETURN m {.*}`

//all node scans, even more

`PROFILE`

`MATCH (m {title:'The Matrix'})`

`RETURN m {.*}`

//index creation

`CREATE INDEX FOR (m:Movie) ON (m.title)`

//check performance on index creation

`PROFILE`

`MATCH (m:Movie {title:'The Matrix'})`

`RETURN m {.*}`

## Leveraging the Count store

`PROFILE`

`MATCH (a:Person)-[:ACTED_IN]->(m:Movie)`

`RETURN m.title AS movie, COUNT(a) AS actors`

`ORDER BY actors DESC`

`LIMIT 5`

//using the count store

`PROFILE`

`MATCH (m:Movie)`

`RETURN m.title AS movie,`

`size(()-[:ACTED_IN]->(m)) AS actors`

`ORDER BY actors DESC`

`LIMIT 5`

## Using Parameters

`:param title => 'The Matrix'`

//Use :params command to show parameters defined earlier

`MATCH (m:Movie)`

`WHERE m.title = $title`

`RETURN m {.*}`
