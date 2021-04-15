This part of the project focuses on recreating the results of Hong et. al. (2013). Specifically, the goal is to determine if a dark matter halo with a cored profile will change the axis ratio evolutions shown in figure 3 of the paper.

The basic structure of this directory is as follows:
## Data
This is where all of the data from the nbody6++ runs are stored, as well as the processed data from each run. Accordingly, there are two folders:

     outputs_*
     pickled_data

- The `outputs_*` folders are the raw data from the nbody6++ runs. I ran tests for rotational velocities 1.2, 0.6, and 0.3. These are in the gitignore, so they will not show up in the actual repository for storage purposes. But, if you want to run the ratio extraction script on Nbody data for 1.2 data (for example), you need to put the conf.3_* files in the directory as: ```SIDM_globular_clusters/axis_ratio_simulations/data/outputs_1p2/conf3s/```. Instructions on how to extract the ratios is below.
- The `pickled_data` folder has the processed data from the extraction runs. You will find:
     - `M.pkl`: the (ordered) eigenvalues of the cluster's mass matrix in each frame. When unpickled, this will give a 3xN matrix, where N is the number of frames from the nbody6++ data.
     - `T.pkl`: the timestamps of each frame. When unpickled, will give a 1xN matrix, where N is the number of frames from the nbody6++ data.
     - `cluster_data.pkl`: data on the cluster to calculate the half-mass relaxation time. When unpickled, will give a list with two values. The first is the number of bodies in the cluster, and the second is the half-mass radius of the cluster.

     How to generate these files is covered below.

## Plots

These are the plots of the axis ratio results. `plotted_ratios.png` is a 1x3 panel of all of the ratios together and `*_analysis.png` are the individual measurements and resulting ratios.

## lib

This is a library of functions that are used in the analyses. Detailed descriptions of what the functions in the library do are listed in the [Documentation Page](https://github.com/danecross/SIDM_GC_axis_ratios/wiki/Documentation).

## scripts

These files run various analyses on NBODY6++ screenshots. Detailed descriptions of what these scripts do [WILL BE ADDED SHORTLY].