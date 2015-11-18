some notes about h2gis usage.

# Alternative jdbc driver
PostGIS has a jdbc:postgres_jts: Driver that let the user the choice to switch between OrbisGIS embedded H2 database or Remote/Local postgres database.

# Create spatial table from csv
```sql
create table roads(the_geom MultiLineString) as select ST_GeomFromText(the_geom) from CSVREAD('/home/user/roads.csv');
```


d8 flow stats mode
```sh
java -Dh2gis.RasterProcessingInMemory=true -Dh2gis.logflowaccumstats=true -Xmx3024M -jar orbisgis.jar $* --nofailmode
```