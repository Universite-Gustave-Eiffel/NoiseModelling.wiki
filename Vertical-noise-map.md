## Create scene

```mysql
-- make buildings table
drop table if exists buildings;
create table buildings ( the_geom GEOMETRY, height double );
INSERT INTO buildings VALUES 
('MULTIPOLYGON (((80 -30 0,80 90 0,-10 90 0,-10 70 0,60 70 0,60 -30 0,80 -30 0)))',5);
drop table if exists sound_source;
create table sound_source(the_geom geometry, db_m100 double,db_m125 double,db_m160 double,db_m200 double,db_m250 double,db_m315 double,db_m400 double,db_m500 double,db_m630 double,
db_m800 double,db_m1000 double,db_m1250 double,db_m1600 double,db_m2000 double,db_m2500 double,db_m3150 double,db_m4000 double,db_m5000 double);
insert into sound_source VALUES ('POINT(200 -18 1.6)', 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100);
INSERT INTO sound_source VALUES ('POINT( -300 -300 0 )',Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0));
INSERT INTO sound_source VALUES ('POINT( 500 500 0 )',Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0));
-- Create Digital elevation model using gaussian 2d function
drop table if exists all_dem;
SET @DOMAIN_XMIN = SELECT ST_XMIN(ST_EXTENT(THE_GEOM)) FROM SOUND_SOURCE;
SET @DOMAIN_XMAX = SELECT ST_XMAX(ST_EXTENT(THE_GEOM)) FROM SOUND_SOURCE;
SET @DOMAIN_YMIN = SELECT ST_YMIN(ST_EXTENT(THE_GEOM)) FROM SOUND_SOURCE;
SET @DOMAIN_YMAX = SELECT ST_YMAX(ST_EXTENT(THE_GEOM)) FROM SOUND_SOURCE;
SET @POINT_COUNT = 50; 
SET @MOUNTAIN_X = -80;
SET @MOUNTAIN_Y = 50;
SET @MONTAIN_WIDTH = 8;
SET @MOUNTAIN_LENGTH = 50;
create table all_dem(the_geom POINT,Z double as ST_Z(the_geom)) as select ST_MAKEPOINT(X * ((@DOMAIN_XMAX - @DOMAIN_XMIN) / @POINT_COUNT) + @DOMAIN_XMIN, Y * ((@DOMAIN_YMAX - @DOMAIN_YMIN) / @POINT_COUNT) + @DOMAIN_YMIN,
-- Gaussian
10 * EXP(-(POWER(X - ((@MOUNTAIN_X - @DOMAIN_XMIN) / (@DOMAIN_XMAX - @DOMAIN_XMIN) * @POINT_COUNT)  ,2) / @MONTAIN_WIDTH  + POWER(Y - ((@MOUNTAIN_Y - @DOMAIN_YMIN) / (@DOMAIN_YMAX - @DOMAIN_YMIN) * @POINT_COUNT) ,2) / @MOUNTAIN_LENGTH ))) the_geom,

null  from (select X from system_range(0,@POINT_COUNT)),(select X Y from system_range(0,@POINT_COUNT)) ;
select (-24 - @DOMAIN_XMIN) / (@DOMAIN_XMAX - @DOMAIN_XMIN) * @POINT_COUNT;
-- Remove dem point too close from buildings
drop table if exists dem;
create spatial index on buildings(the_geom);
create table dem as select d.the_geom, d.Z from all_dem d where (select COUNT(*) near from buildings b where d.the_geom && b.the_geom AND ST_DISTANCE(d.the_geom, b.the_geom) < 1) = 0;
```
## Create vertical receiver points positions
```mysql
SET @DOMAIN_XMIN = -130;
SET @DOMAIN_XMAX = 214;
SET @DOMAIN_YMIN = 68;
SET @DOMAIN_YMAX = -27;
SET @DOMAIN_ZMIN = -4;
SET @DOMAIN_ZMAX = 20;
SET @POINT_COUNT = 200; 
SET @POINT_ZCOUNT = 40; 
drop table if exists receivers_cut;
create table receivers_cut(gid serial, the_geom POINT,Z double as ST_Z(the_geom)) as select null,ST_MAKEPOINT(((@DOMAIN_XMAX - @DOMAIN_XMIN) * (XY/@POINT_COUNT)) + @DOMAIN_XMIN, (@DOMAIN_YMAX - @DOMAIN_YMIN) * (XY/@POINT_COUNT) + @DOMAIN_YMIN,(@DOMAIN_ZMAX - @DOMAIN_ZMIN) * (Z/@POINT_ZCOUNT) + @DOMAIN_ZMIN) the_geom, null  from (select X::double XY from system_range(0,@POINT_COUNT)),(select X::double Z from system_range(0,@POINT_ZCOUNT)) ;
```

## Do sound propagation
```groovy
import org.orbisgis.noisemap.core.jdbc.PointNoiseMap;
import org.h2gis.h2spatialapi.EmptyProgressVisitor;
import groovy.sql.Sql;

def sql = Sql.newInstance(grv_ds);
PointNoiseMap nm = new PointNoiseMap("BUILDINGS", "SOUND_SOURCE", "RECEIVERS_CUT");
nm.setHeightField("HEIGHT")
nm.setDemTable("DEM");
nm.setSoundDiffractionOrder(2);
nm.setSoundReflectionOrder(1);
def result = null
sql.cacheConnection() { connection ->
     nm.initialize(connection, new EmptyProgressVisitor());
     result = nm.evaluateCell(connection, 0, 0, new EmptyProgressVisitor());
}
// Create table
// Create table
sql.execute("DROP TABLE IF EXISTS RECEIVER_LVL")
sql.execute("CREATE TABLE RECEIVER_LVL(GID integer, db numeric)")
for( pt in result) {
     sql.execute("INSERT INTO RECEIVER_LVL VALUES (?,?);",pt.getReceiverRecordRow(), pt.getReceiverLvl())
}
```
## Create noise map
```mysql
drop table if exists receiver_cloud,delaun;
create table receiver_cloud(the_geom POINT) as select ST_MAKEPOINT(ST_X(the_geom), ST_Z(the_geom), db) the_geom from RECEIVER_LVL A JOIN RECEIVERS_CUT B ON A.GID = B.GID;
insert into receiver_cloud values ((SELECT ST_UPDATEZ(ST_TRANSLATE(ST_POINTN(ST_TOMULTILINE(ST_EXTENT(the_geom)),1),-1,-1),0) from receiver_cloud));
insert into receiver_cloud values ((SELECT ST_UPDATEZ(ST_TRANSLATE(ST_POINTN(ST_TOMULTILINE(ST_EXTENT(the_geom)),3),1,1),0) from receiver_cloud));
create table delaun as select ST_DELAUNAY(ST_ACCUM(the_geom)) the_geom from receiver_cloud;
drop table if exists tri_lvl,tricontouring_noise_map;
create table tri_lvl as select * from ST_EXPLODE('delaun');
create table tricontouring_noise_map AS SELECT * from ST_TriangleContouring('TRI_LVL',31622, 100000, 316227, 1000000, 3162277, 1e+7, 31622776, 1e+20);
-- Merge adjacent triangle into polygons (multiple polygon by row, for unique isoLevel and cellId key)
-- Merge triangle together to reduce the number of rows
drop table if exists multipolygon_iso;
create table multipolygon_iso as select IDISO, ST_UNION(ST_ACCUM(the_geom)) THE_GEOM FROM tricontouring_noise_map GROUP BY IDISO;
-- Explode each row to keep only a polygon by row
drop table if exists contouring_noise_map;
create table contouring_noise_map as select the_geom,idiso from ST_Explode('MULTIPOLYGON_ISO');
```