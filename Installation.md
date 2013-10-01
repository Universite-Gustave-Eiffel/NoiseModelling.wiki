Download and install the OrbisGIS **4** DAILY SNAPSHOT at http://www.orbisgis.org/download.

Then open the Plugin Manager.
![Plug-in manager](images/orbisgis.png)

Add the default plugin repository by clicking on the button *Add plugin repository* at the bottom right.

Type noise in the search bar.

Left-click on the noise map plugin, then left-click on the *Download & Start* button.


![Noise plug-in](images/orbisgis2.png)

Currently this tool requires an external library to compute the Delaunay Triangulation of the space between buildings, available at http://www.cs.cmu.edu/~quake/triangle.html. If you are using Linux, it should be available via your package manager. On Windows, you have to download the binary program and add it in the PATH environment variable (to be able to call it from anywhere). We plan to remove this dependency because OrbisGIS has embedded its own Delaunay library called [JDelaunay](https://github.com/irstv/jdelaunay).