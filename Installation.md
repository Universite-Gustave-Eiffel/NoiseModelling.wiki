## OrbisGIS with internet access

1. Download and install the OrbisGIS **V4.0** La Rochelle – Snapshot (based on GDMS2) at http://www.orbisgis.org/download. (Please note that NoiseM@p is not currently compatible with version 4.1 and later).

2. Then, open the Plugin Manager.
![Plug-in manager](images/orbisgis.png)

3. Add the default plugin repository by clicking on the button *Add plugin repository* at the bottom right.

4. Type "noise" in the search bar. Left-click on the NoiseM@p plugin, then, left-click on the **Download & Start** button.


![Noise plug-in](images/orbisgis2.png)

You can now build a noise map.

[[NoiseM@p-Quick-Start]] Demonstration without input data;

## OrbisGIS without internet access

Download the following files and save them in the **bundle** sub-directory:

 - http://plugins.orbisgis.org/org/noisemap/noisemap/1.1.1/noisemap-1.1.1.jar
 - http://plugins.orbisgis.org/org/apache/commons/commons-math/2.2/commons-math-2.2.jar

Start OrbisGIS. Noise m@ap functions will be added to the internal sql engine. To test it, you can type **BR_** in the search bar of SQL window function list. If you see BR_TRIGRID then the installation is ready.