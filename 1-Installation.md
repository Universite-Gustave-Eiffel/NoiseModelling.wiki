## Release version of NoiseMap

You can try NoiseMap using an old version of OrbisGIS in a ready package published here:

https://github.com/Ifsttar/NoiseMap/releases/download/2.0.0/orbisgis.zip

You have to install **Java** from version 7 (Greater is ok)

Just unzip the file orbisgis.zip and run the file named **orbisgis.jar** . 

You can now build a noise map.

You are ready to skip to the next tutorial

[[2-NoiseM@p-Quick-Start]] demonstration without input data;

## Or latest OrbisGIS with internet access

1. [Download and run the V5.1 Molene – Snapshot (based on H2GIS)](http://orbisgis.org/#download).

2. Then, open the Plugin Manager.
![Plug-in manager](images/orbisgis.png)

3. Add the snapshot plugin repository by clicking on the button *Add plugin repository* at the bottom right.
![Add snapshot](images/add_snapshot_1.png)

4. Type `http://nexus.orbisgis.org/content/shadows/obr-snapshot/.meta/obr.xml` then click on the refresh button.
![Add snapshot uri](images/add_snapshot_2.png)

5. Select **System** tab then type `noise` in the search bar. Left-click on the **noisemap-h2-osgi** plugin, then, left-click on the **Download & Start** button.
![Noise plug-in](images/download_start_noisemap.png)

6. **Restart** OrbisGIS

You can now build a noise map.

[[2-NoiseM@p-Quick-Start]] demonstration without input data;

<!---
Can't do that while noisemap is not released (require H2GIS to be released before)
## OrbisGIS without internet access
Download the following files and save them in the **bundle** sub-directory:

 - http://plugins.orbisgis.org/org/noisemap/noisemap/1.1.1/noisemap-1.1.1.jar
 - http://plugins.orbisgis.org/org/apache/commons/commons-math/2.2/commons-math-2.2.jar

Start OrbisGIS. Noise m@p functions will be added to the internal sql engine. To test it, you can type **BR_** in the search bar of SQL window function list. If you see BR_TRIGRID then the installation is ready.
-->