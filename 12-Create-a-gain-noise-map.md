# !!This tutorial is currently being written

The function BR_TriGrid is useful to generate automatically the receivers coordinates and get a noise map to display.

However if the geometries or parameters are changed then the receivers coordinates too.

In order to obtain the same receiver coordinates, we will have to provide it.

The function BR_PTGrid is the same function as BR_TriGrid but it take an aditionnal indexed receiver coordinates.

Here a sample of how to generate a receiver list based on existing roads and buildings:

```sql
SET @ROADS_RECEIVER_MINIMAL_DISTANCE = 0.5;
SET @BUILDINGS_RECEIVER_MINIMAL_DISTANCE = 1;
SET @DIST_RECEIVER = 15.0;
SET @DENSIFY_DIST_RECEIVER = 2;
SET @RECEIVER_HEIGHT = 1.6;
SET @XCOUNT = SELECT ROUND((ST_XMAX(THE_GEOM) - ST_XMIN(THE_GEOM)) / @DIST_RECEIVER)::integer FROM FENCE;
SET @YCOUNT = SELECT ROUND((ST_YMAX(THE_GEOM) - ST_YMIN(THE_GEOM)) / @DIST_RECEIVER)::integer FROM FENCE;
SET @XMIN = SELECT ST_XMIN(THE_GEOM) FROM FENCE;
SET @YMIN = SELECT ST_YMIN(THE_GEOM) FROM FENCE;

drop table if exists buildings, roads;
create table roads as select the_geom from st_explode('(select ST_ToMultiSegments(st_simplifypreservetopology(st_linemerge(the_geom), @DENSIFY_DIST_RECEIVER)) the_geom  from ROADS_SRC)');
create spatial index on roads(the_geom);
create table buildings as select st_precisionreducer(st_simplifypreservetopology(the_geom, 0.1),1) the_geom from BUILDINGS_ZONE;
create spatial index on buildings(the_geom);

-- Areas around buildings without receivers

drop table if exists buildings_buffer_tmp;
create table buildings_buffer_tmp as select st_densify(st_union(st_accum(st_buffer(st_intersection(f.the_geom, st_precisionreducer(b.the_geom, 3)), @BUILDINGS_RECEIVER_MINIMAL_DISTANCE,'endcap=square join=bevel'))), @DENSIFY_DIST_RECEIVER) the_geom from buildings b, fence f where f.the_geom && b.the_geom and st_intersects(f.the_geom, b.the_geom);
drop table if exists buildings_buffer;
create table buildings_buffer as select * from st_explode('buildings_buffer_tmp');
create spatial index on buildings_buffer(the_geom);
drop table if exists buildings_buffer_tmp;

-- Remove grid points inside buildings or roads buffer

drop table if exists additional_points;

create table additional_points as select ST_MAKEPOINT(@XMIN + (X % @XCOUNT) * @DIST_RECEIVER, @YMIN + (X::integer / @XCOUNT::integer) * @DIST_RECEIVER, @RECEIVER_HEIGHT) the_geom from system_range(0,@XCOUNT * @YCOUNT);

insert into ADDITIONAL_POINTS select r.the_geom from st_explode('(select ST_REMOVEDUPLICATEDCOORDINATES(st_collect(st_tomultipoint(st_densify(st_buffer(r.the_geom, @ROADS_RECEIVER_MINIMAL_DISTANCE + 0.1,''endcap=square join=mitre ''), @DENSIFY_DIST_RECEIVER)))) the_geom from roads r, fence f where r.the_geom && f.the_geom)') r, fence f where st_intersects(r.the_geom, f.the_geom);

delete from additional_points a where exists (select 1 from buildings b where a.the_geom && b.the_geom and ST_distance(b.the_geom, a.the_geom) < @BUILDINGS_RECEIVER_MINIMAL_DISTANCE limit 1);

delete from additional_points a where exists (select 1 from roads r where st_expand(a.the_geom, 1) && r.the_geom and st_distance(a.the_geom, r.the_geom) < @ROADS_RECEIVER_MINIMAL_DISTANCE limit 1);

-- Create a triangle mesh of the union of buildings, roads and grid points

drop table if exists mesh_input;
create table mesh_input as select * from st_explode('(select st_union(st_collect(st_precisionreducer(m.the_geom,2))) the_geom from buildings_buffer  m)') d;
insert into mesh_input(the_geom) select the_geom from additional_points;
create spatial index on mesh_input(the_geom);

-- Create a mesh of the free field areas

drop table if exists mesh;
create table mesh(pk_mesh serial, the_geom geometry, pk_v1 integer, pk_v2 integer, pk_v3 integer) as select null, the_geom, null, null, null from st_explode('(select st_constraineddelaunay(st_collect(the_geom)) the_geom from mesh_input)') m where not exists (select 1 from buildings_buffer b where b.the_geom && m.the_geom and st_contains(b.the_geom, st_centroid(m.the_geom)) limit 1) and not exists (select 1 from ROADS R where R.the_geom && m.the_geom and ST_DISTANCE(r.the_geom, m.the_geom) < 0.01 limit 1);

-- Create a table with indexed vertices of triangles

drop table if exists indexed_points;
create table indexed_points(pk_point serial, the_geom point) as select null, ST_MAKEPOINT(ST_X(the_geom), ST_Y(THE_GEOM), @RECEIVER_HEIGHT) the_geom from ST_EXPLODE('(SELECT ST_RemoveDuplicatedCoordinates(ST_COLLECT(ST_TOMULTIPOINT(the_geom))) the_geom from mesh)');
create spatial index on indexed_points(the_geom);
update mesh set pk_v1 = (select pk_point from indexed_points ip where st_expand(ST_POINTN(ST_EXTERIORRING(mesh.the_geom), 1), 1, 1) && ip.the_geom order by st_distance(mesh.the_geom, ip.the_geom) ASC LIMIT 1), pk_v2 = (select pk_point from indexed_points ip where st_expand(ST_POINTN(ST_EXTERIORRING(mesh.the_geom), 2), 1, 1) && ip.the_geom order by st_distance(mesh.the_geom, ip.the_geom) ASC LIMIT 1), pk_v3 = (select pk_point from indexed_points ip where st_expand(ST_POINTN(ST_EXTERIORRING(mesh.the_geom), 3), 1, 1) && ip.the_geom order by st_distance(mesh.the_geom, ip.the_geom) ASC LIMIT 1);
```