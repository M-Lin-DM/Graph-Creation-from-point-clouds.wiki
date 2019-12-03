Welcome to the Graph-Creation-from-point-clouds wiki!

# Overview

In this repository I have included four function files which create graphs according to different rules. Each function takes a set of points (nodes) in a space of arbitrary dimensionality, and decides whether each pair of nodes is connected. The functions output the network in the form of an edgelist: each row is one edge [node i, node j, distance between].
See *Compare_graph_creation_functions.m* for a script to create the figures below.


# K nearest-neighbors Graph

Connect each node to its k nearest neighbors. [node i, node j, distance] is included in edgelist if j is a nearest neighbor of i (the reverse may or may not be true). This type of graph creation rule produces directed edges due to the asymmetry of KNN.

![im](https://github.com/M-Lin-DM/Graph-Creation-from-point-clouds/blob/master/K_sweep.png)

# Epsilon ball Graph

Connect each node to all others within a distance ε. This graph will be undirected. 
![im](https://github.com/M-Lin-DM/Graph-Creation-from-point-clouds/blob/master/epsilon_sweep.png)

# Tau Rule Graph

This graph decides whether each pair of nodes are connected according to the tau rule (see code). As of now I cant find the source where I learned about this.
![im](https://github.com/M-Lin-DM/Graph-Creation-from-point-clouds/blob/master/tau_Sweep.png)

# Create 2D rectangular lattice graph
This allows you to obtain the set of edges connecting points in a rectangular lattice.
![im](https://github.com/M-Lin-DM/Graph-Creation-from-point-clouds/blob/master/int_sweep_2Dlattice.png)
