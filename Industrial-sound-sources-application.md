First, define buildings geometry:
```mysql
-- make buildings table
drop table if exists buildings;
create table buildings ( the_geom GEOMETRY );
-- Insert 4 buildings
INSERT INTO buildings (the_geom) VALUES (ST_GeomFromText('MULTIPOLYGON (((0 20 0,20 20 0,20 60 0,0 60 0,0 20 0)))'));
INSERT INTO buildings (the_geom) VALUES (ST_GeomFromText('MULTIPOLYGON (((20 0 0,100 0 0, 100 20 0,20 20 0, 20 0 0)))'));
INSERT INTO buildings (the_geom) VALUES (ST_GeomFromText('MULTIPOLYGON (((80 30 0,80 90 0,-10 90 0,-10 70 0,60 70 0,60 30 0,80 30 0)))'));
INSERT INTO buildings (the_geom) VALUES (ST_GeomFromText('POLYGON ((137 89 0, 137 109 0, 153 109 0, 153 89 0, 137 89 0))'));
INSERT INTO buildings (the_geom) VALUES (ST_GeomFromText('MULTIPOLYGON (((140 0 0,230 0 0, 230 60 0, 140 60 0,140 40 0,210 40 0,210 20 0, 140 20 0, 140 0 0)))'));
```

Then, create two punctual sound sources with uniform spectrum of 80 dB(A) and 100 dB(A) for each third octave band, between 100Hz and 5000Hz:

```mysql
drop table if exists sound_source;
create table sound_source(the_geom geometry, db_m100 double,db_m125 double,db_m160 double,db_m200 double,db_m250 double,db_m315 double,db_m400 double,db_m500 double,db_m630 double,
db_m800 double,db_m1000 double,db_m1250 double,db_m1600 double,db_m2000 double,db_m2500 double,db_m3150 double,db_m4000 double,db_m5000 double);
insert into sound_source values ('POINT (110 60)'::geometry, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80, 80);
insert into sound_source values ('POINT (26 61)'::geometry, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100);
```

Just for extending the noise map calculation zone, add 2 "artificial" source points (with a sound power of -inf dB, i.e. Log10(0)) to specify a "bounding box" of triangulation zone (choose the source points such as they are localized at the extremity of the bounding box you want to consider):
```mysql
INSERT INTO sound_source (the_geom, db_m100,db_m125,db_m160,db_m200,db_m250,db_m315,db_m400,db_m500,db_m630,
db_m800,db_m1000,db_m1250,db_m1600,db_m2000,db_m2500,db_m3150,db_m4000,db_m5000) VALUES (ST_GeomFromText('POINT( -300 -300 0 )'),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0));
INSERT INTO sound_source (the_geom, db_m100,db_m125,db_m160,db_m200,db_m250,db_m315,db_m400,db_m500,db_m630,
db_m800,db_m1000,db_m1250,db_m1600,db_m2000,db_m2500,db_m3150,db_m4000,db_m5000) VALUES (ST_GeomFromText('POINT( 500 500 0 )'),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0),Log10(0));
```

Calculate the sound propagation from sources between buildings, with the following parameters :
 
 - buildings (polygons) 
 - sources (points & lines)
 - sound level field name (string)
 - maximum propagation distance from the sound source (double meter)
 - subdivision level 4^n cells (int): if n=0, the whole calculation domain is consider in one step
 - roads width (meter): used only for line sources, but this parameters should be given
 - density of receivers near roads (meter): used only for line sources, but this parameters should be given
 - maximum area of receivers triangles (square meter): when decreasing this value, the quality of the sound map representation increases, but the computational time increases.
 - sound reflection order (int)
 - sound diffraction order (int)
 - absorption coefficient of walls ([0-1] double) 
```mysql
drop table if exists tri_lvl;
create table tri_lvl as SELECT * from BR_TriGrid(buildings,sound_source,'db_m',750,50,0,1.5,2.8,10,4,1,0.23);
-- Use the triangle area contouring interpolation (split triangle covering level parameter)
-- iso lvls in w corresponding to dB->'45,50,55,60,65,70,75,200'
-- the output iso will be [-inf to 45] -> 0 ]45 to 50] -> 1 etc..
-- Theses levels corresponding to the ranges specified in the standart NF S 31 130
create table tricontouring_noise_map AS SELECT * from ST_TriangleContouring(tri_lvl,'db_v1','db_v2','db_v3','31622, 100000, 316227, 1000000, 3162277, 1e+7, 31622776, 1e+20');
-- Merge adjacent triangle into polygons (multiple polygon by row, for unique isoLevel and cellId key)
-- Merge triangle together to reduce the number of rows
create table multipolygon_iso as select * from ST_TABLEGEOMETRYUNION(tricontouring_noise_map);
-- Explode each row to keep only a polygon by row
drop table if exists contouring_noise_map;
create table contouring_noise_map as select the_geom,idiso from ST_Explode(multipolygon_iso);
drop table multipolygon_iso purge;
```

![Result of sound propagation](images/industrial_noisemap.png)