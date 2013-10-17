To install Neo4J on the Dev box:

1. Download and unzip neo4j. 
1. Locate the file `neo4j-server.properties` (under folder "conf").
1. Comment out the following line: `org.neo4j.server.database.location=data/graph.db`
1. In order to use the iati-xml files as the source data, add the following line: `org.neo4j.server.database.location=/home/administrator/data/iati-xml`.
1. From terminal go to bin folder of neo4j and `./neo4j start` command should start the server and webadmin.
1. Access the webadmin from `http://localhost:7474/webadmin`