# Preparing Your Data in the Right Coordinate System

In several input files, you need to specify coordinates, e.g road network. It is
strongly suggested not to use WGS84 coordinates (i.e. GPS coordinates). Acoustic propagation formulas make the assumption that coordinates are metric.
Many countries and regions have custom coordinate system defined, optimized for usages in
their appropriate areas. It might be best to ask some GIS specialists in your region of interest
what the most commonly used local coordinate system is and use that as well for your data.
If you don’t have any clue about what coordinate system is used in your region, it might be best
to use the Universal Transverse Mercator coordinate system. This coordinate system divides the
world into multiple bands, each six degrees width and separated into a northern and southern
part, which it calls UTM zones (see http://en.wikipedia.org/wiki/UTM_zones#UTM_
zone for more details). For each zone, an optimized coordinate system is defined. Choose the
UTM zone which covers your region (Wikipedia has a nice map showing the zones) and use its
coordinate system.

*section partially extracted from MatSIM documentation*

# About traffic data

You have to join with each road segment the following attributes:

 - Average light vehicle by hour
 - Average heavy vehicle by hour
 - Beginning of road height. Used to compute slope.
 - End of road height. Used to compute slope.
 - 2D length of road. Used to compute slope.
 - Average light vehicle speed
 - Average heavy vehicle speed

Theses values will then be used by computation core to compute the **noise emission level**.

# About noise propagation

In order to produce noise maps the **noise emission level** have to propagate between buildings and over the ground and roof.

The noise propagation module requires the following information:
- Land cover
    - Law, meadow, field of cereals G=1
    - Undergrowth (resinous or decidious) G=1
    - non-compacted earth G=0.7
    - Compacted earth, track G=0.3
    - Road surface G=0
    - Smooth concrete G=0
 - Digital elevation model. A cloud of `X,Y,Z` points
 - Buildings polygons (`X,Y,Z` envelopes with Z being the bottom of wall) and height of building
 - Road geometry with **noise emission level** at each frequency band
