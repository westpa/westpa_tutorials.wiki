= K+/18-Crown-6 Ether Dissociation with the WExplore Plugin with GROMACS =
== Introduction ==
For many biomolecular systems, it can be difficult to capture all of the slow motions in one or two collective variables. This can hinder sampling of the events of interest. The WExplore algorithm was developed to perform weighted ensemble sampling in a many-dimensional space by using a hierarchical binning scheme of Voronoi polyhedra. This allows a user to broadly explore the dynamics of their system of interest along many dimensions, starting from only a single initial structure.

The key quantity to enable this is a distance metric: a way of measuring the distance between two trajectories at a given
point in time. In order to assign a given trajectory, X, to a region, this metric is used to calculate the distance from X to a set of “images” that define the Voronoi polyhedra. The trajectory X is then assigned to the region whose image has the smallest such distance. To efficiently assign trajectories to regions in a high-dimensional space, a hierarchy of regions is employed: a small set of very large regions tile the full space, each of which are tiled by a set of smaller regions, which are themselves tiled by smaller regions, and so on. The WESTPA-WExplore plugin defines the hierarchical regions on-the-fly; assigns trajectories to regions; and balances trajectories between the hierarchical regions. The user only needs to define the distance metric appropriate for their system and set a few parameters of the algorithm.

=== Learning Objectives ===
This tutorial covers the installation and use of the WESTPA-WExplore plugin for a simple system: the dissociation of a K+ ion from 18-crown-6 ether. 

Specific learning objectives include:
*How to install and use the WExplore-WESTPA plugin
*How to de1ne and implement a distance metric for use in WExplore simulation
*Determining appropriate values for WExplore-specific parameters for a system of interest
*Analyzing simulations by inspecting properties of the Voronoi “images”

Users with some WESTPA experience should be able to successfully apply WExplore to their system of interest using their own customized distance metric.

== Prerequisites ==
Users should have completed the Beginner and Intermediate tutorials. Users should have an understanding of the WExplore algorithm: how the region hierarchy is defined; how it progressively discovers regions; and how the hierarchical balancing algorithm works. Details of the algorithm can be found in previous work [7].

=== Computational Requirements ===
This tutorial requires 500 MB of disk space. This simulation takes ~1.5 hours of wall clock time to complete (50 iterations) using 8 threads of a 4 GHz Intel Core i7 processor.

== Installation and Con1guration of the WESTPA-WExplore Plugin ==

== Preparing the Simulation ==

=== The System ===

=== Distance Metric ===

=== Setting Parameters ===

=== Choosing an Initial State ===

=== Other Parameters ===

=== Preparing the Simulation Environment ===

== Running the Simulation ==

== Analyzing the WExplore Simulations ==

== Conclusion ==