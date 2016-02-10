*Polyglot persistence*: multiple storage backends are used in the application.

## User management

Stored in a traditional RDBMS, managed by ActiveRecord.

## Artist data

Stored in a graph database (Neo4J), managed by an ActiveRecord-like interface layer (neo4jrb).

The graph database stores the (cached) materialized entities and the relationships between them. Relationships are added, removed and modified on the fly in the virtualization layer, that processes every request from the application layer. This virtualization layer checks the validity and consistency of the data in the graph database, and creates, updates and modifies nodes.

The virtualization layer is also responsible for maintaining the node relationships in the database. For example, if a Spanish hip-hop artist is added, the relations for Spain and hip-hop must be added to the graph. These relationships are defined dynamically, and can describe anything from geographical proximity to rhythm and color of the music.

The primary node types are:
- Artist
- Group
- Release
- Country
- Genre
- LyricalTheme
- ~~Instrument~~

Secondary node types:
- ArtistName: represents an artist's name or alias
- GroupName: represents a group's name or alias
- City

Some nodes have a longer cacheability than others.