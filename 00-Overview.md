# History

The NoiseM@ap project started within the reasearch project Eval-PDU, funded by the French National Research Agency (ANR) in 2009. During the project, it was decided to produce a tool that would be fully implemented in a GIS software, in order to produce noise maps for evaluating the noise impact on urban mobility plans. It was expected to propose an alternative of commercial software, as a free tool, which will be able to produce environmental noise maps on very large urban areas, requiring few computational resources, while providing relevant results. This tool was integrated in the OrbisGIS software and applied with success to the study the noise effect of several mobility plans of the Nantes metropolis.

Since this first study, many developments have been focused on NoiseM@ap, in order to enhance both the noise calculation method and its integration within a full and simple system dedicating to environmental noise evaluation (data managing, noise exposure calculation, interactive noise maps...). The future of NoiseM@ap is to become a reference tool for a large community (researchers, students, teachers, engineers...) in order to predict, to manage, to study... environmental noise.

# Principle

The noise calculation method implemented within the NoiseM@ap plugin is based on the standard French method called NMPB 2008, as a reference method to be used under the Directive 2002/49/EC relating to the assessment and management of environmental noise (Read More).

Most of algorithms within the NoiseM@ap plugin, mainly for the calculation of the sound propagation, are based on spatial analysis methods which allow to optimize and to reduce the complexity of the sound propagation path search in urban areas. Each part of the computation process has been split in several SQL functions thanks to the H2GIS datatabase available within OrbisGIS. This open tool-box help the user to produce noise maps beyond the limitation of a monolithic computation software. However, the GIS environment allows to produce noise results with a high level of graphical representation, by coupling if necessary with other geospatial databases such as demographic data. For example, using GIS analysis methods, the user can easily compute a map of population exposure. 

