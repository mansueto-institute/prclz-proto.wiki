1. set up a Postgres instance

2. enable the PostGIS extension
```
 CREATE EXTENSION postgis;
 CREATE EXTENSION postgis_topology;
```

3. install `osm2psql` (_not_ `osm2postgis`; the former is a battle-tested C++ tool, the latter is a mostly-dead Java project)

on mac: 
```
brew install osm2psql
```
on linux: the tool is available from the standard `apt` and `yum` repos

4. grab your pbf file from geofabrik.de

5. import away
```
osm2pgsql -l -d <your database name> -U <your username> ~/Downloads/sierra-leone-latest.osm.pbf
```

benchmarks: 
Sierra Leone, 32 MB (5259881 nodes, 726524 ways, 986 relations): 27 seconds
