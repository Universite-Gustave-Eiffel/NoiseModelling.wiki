```groovy
import org.orbisgis.noisemap.core.jdbc.TriangleNoiseMap;
import org.h2gis.h2spatialapi.EmptyProgressVisitor;
import groovy.sql.Sql;

def sql = Sql.newInstance(grv_ds);

TriangleNoiseMap nm = new TriangleNoiseMap("result", "BATI_HAUTEUR", "SOURCE_SOURCE_2002_MERGED");
nm.setHeightField("HAUTEUR")
//nm.setDemTable("DEM");
nm.setSoundDiffractionOrder(1);
nm.setSoundReflectionOrder(2);
//nm.setMaximumArea(30);
def result = null
sql.cacheConnection() { connection ->
     def begin = System.currentTimeMillis()
     nm.initialize(connection, new EmptyProgressVisitor());
     result = nm.evaluateCell(connection, 0, 0, new EmptyProgressVisitor());
     print "Compute done in "+(System.currentTimeMillis()-begin)+ " ms"
}
// Create table
sql.execute("DROP TABLE IF EXISTS TRI_LVL")
sql.execute("CREATE TABLE TRI_LVL(the_geom POLYGON, db_v1 double, db_v2 double, db_v3 double)")
for( tri in result) {
     sql.execute("INSERT INTO TRI_LVL(THE_GEOM, db_v1, db_v2, db_v3) VALUES (?,?,?,?);",tri.getTriangle(), tri.getV1(), tri.getV2(), tri.getV3())
}
sql.execute("""-- Use the triangle area contouring interpolation (split triangle covering level parameter)
-- iso lvls in w corresponding to dB->'45,50,55,60,65,70,75,200'
-- the output iso will be [-inf to 45] -> 0 ]45 to 50] -> 1 etc..
-- Theses levels corresponding to the ranges specified in the standart NF S 31 130
drop table if exists tricontouring_noise_map;
create table tricontouring_noise_map AS SELECT * from ST_TriangleContouring('TRI_LVL','db_v1','db_v2','db_v3',31622, 100000, 316227, 1000000, 3162277, 1e+7, 31622776, 1e+20);
-- Merge adjacent triangle into polygons (multiple polygon by row, for unique isoLevel and cellId key)
-- Merge triangle together to reduce the number of rows
drop table if exists multipolygon_iso;
create table multipolygon_iso as select IDISO, ST_UNION(ST_ACCUM(the_geom)) THE_GEOM FROM tricontouring_noise_map GROUP BY IDISO;
-- Explode each row to keep only a polygon by row
drop table if exists contouring_noise_map;
create table contouring_noise_map as select the_geom,idiso from ST_Explode('MULTIPOLYGON_ISO');
""")
```