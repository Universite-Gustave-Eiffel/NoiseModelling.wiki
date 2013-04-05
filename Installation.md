Download and install OrbisGIS **4** DAILY SNAPSHOT on http://www.orbisgis.org/download.

Then show the plug-in manager
![Plug-in manager](images/orbisgis.png)

Add the default plug-in repository by clicking in the bottom right button "Add plug-in repository"

Type noise in the search bar.

Left click on the noise map plugin then left click on "Download & Start" button.


![Noise plug-in](images/orbisgis2.png)

Currently this tool require an external software to compute the Delaunay Triangulation of the space between buildings. You can find it here http://www.cs.cmu.edu/~quake/triangle.html. If your are using Linux it should be in the os package manager. On windows you have to download the binary program and add it in the PATH environment variable (to be able to call it everywhere). We plan to remove this dependency because OrbisGIS embed its own Delaunay lib called [JDelaunay](https://github.com/irstv/jdelaunay)