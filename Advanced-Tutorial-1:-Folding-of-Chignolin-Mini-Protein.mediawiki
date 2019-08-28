= Folding of Chignolin Mini-Protein with AmberTools18 =
== Introduction ==
Protein folding processes have been challenging to simulate due to the relatively long time scales involved. In this tutorial, we will use WESTPA to simulate the folding and unfolding of the chignolin mini-protein and to calculate the corresponding rate constants. We will run steady-state WE simulations of chignolin folding and unfolding processes separately. We will also compare the results of these simulations with those from brute force MD simulations, demonstrating the correctness and potential usefulness of the WE strategy.

=== Learning Objectives ===
This tutorial demonstrates how steady state WE simulations can be used to generate pathways and rate constants for both protein folding and unfolding processes.

Specific learning objectives include:
*How to use brute force simulations to identify appropriate
initial and/or a target states
*How to obtain the probability flux into the target state
of a WESTPA simulation, how to convert it to a mean
rate constant, and how to interpret the results

=== Prerequisites ===
Users should have completed the Basic Tutorial.

=== Computational Requirements ===
We note that significantly more computing time is required for the folding simulations to yield converged rate constants and hence we suggest the user should start with the unfolding simulations. In particular, the WE unfolding simulation required ~53 hours for 1000 iterations on 32 CPU cores of 2.6 GHz Intel Xeon processors (~5 GB of disk space) while the WE folding simulation required ~8 days for 10,000 iterations (200 ns of molecular time) using the same resource (~50 GB of disk space). To become familiar with setting up and running the WE simulations, the users can carry out several iterations.  Also, the brute-force simulation described below can be performed for tens of ns, as we benchmarked this system to produce ~150 ns per day on one of the above-mentioned CPUs. Output files for 1000 iterations of the WE unfolding and 10000 iterations of the WE folding simulations (as well as for 4 us of the brute-force simulation) can be found in the corresponding subdirectories. These files should be used for the analysis procedures outlined below.

== The System ==

== Brute Force Simulations ==

=== Overview ===

=== Running and Analyzing the Brute Force Simulations ===

== Using WESTPA ==

=== Overview ===

=== Choosing an Initial State ===

=== Files for Dynamics ===

=== Preparing the Simulation Environment ===

=== Equilibrium vs Steady State WE ===

=== Progress Coordinate, Binning Scheme and tau value ===

=== Other WE Parameters ===

=== Initializing and Running the WE Simulations ===

=== Monitoring and Analyzing the WE Simulations ===

== Conclusion ==

