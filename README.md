# desafio-neo4j-dio

// Nós
CREATE (u1:User {name: "Ana"});
CREATE (u2:User {name: "Carlos"});

CREATE (m1:Movie {title: "Inception", year: 2010});
CREATE (s1:Series {title: "Stranger Things", year: 2016});

CREATE (g1:Genre {name: "Sci-Fi"});
CREATE (g2:Genre {name: "Drama"});

CREATE (a1:Actor {name: "Leonardo DiCaprio"});
CREATE (a2:Actor {name: "Millie Bobby Brown"});

CREATE (d1:Director {name: "Christopher Nolan"});

// Relacionamentos
CREATE (u1)-[:WATCHED {rating: 5}]->(m1);
CREATE (u2)-[:WATCHED {rating: 4}]->(s1);

CREATE (a1)-[:ACTED_IN]->(m1);
CREATE (a2)-[:ACTED_IN]->(s1);

CREATE (d1)-[:DIRECTED]->(m1);

CREATE (m1)-[:IN_GENRE]->(g1);
CREATE (s1)-[:IN_GENRE]->(g2);
