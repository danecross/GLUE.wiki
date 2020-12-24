This part of the project focuses on recreating the results of Hong et. al. (2013). Specifically, the goal is to determine if a dark matter halo with a cored profile will change the axis ratio evolutions shown in figure 3 of the paper.

The basic structure of this directory is as follows:
## Data
This is where all of the data from the nbody6++ runs are stored, as well as the processed data from each run. Accordingly, there are two folders:

     outputs_*
     pickled_data

- The `outputs_*` folders are the raw data from the nbody6++ runs. I ran tests for rotational velocities 1.2, 0.6, and 0.3. These are in the gitignore, so they will not show up in the actual repository for storage purposes. But, if you want to run the ratio extraction script on Nbody data for 1.2 data (for example), you need to put the conf.3_* files in the directory to the conf.3_* files must look like: ```SIDM_globular_clusters/axis_ratio_simulations/data/outputs_1p2/conf3s/```. Instructions on how to extract the ratios is below.
- The `pickled_data` folder has the processed data from the extraction runs. You will find:
     - `M.pkl`: the (ordered) eigenvalues of the cluster's mass matrix in each frame. When unpickled, this will give a 3xN matrix, where N is the number of frames from the nbody6++ data.
     - `T.pkl`: the timestamps of each frame. When unpickled, will give a 1xN matrix, where N is the number of frames from the nbody6++ data.
     - `cluster_data.pkl`: data on the cluster to calculate the half-mass relaxation time. When unpickled, will give a list with two values. The first is the number of bodies in the cluster, and the second is the half-mass radius of the cluster.

     How to generate these files is covered below.

## Plots

These are the plots of the axis ratio results. `plotted_ratios.png` is a 1x3 panel of all of the ratios together and `*_analysis.png` are the individual measurements and resulting ratios.

## Scripts
The scripts used for the analysis are the following:

     axis_convergence.py
     ratios_graphing.py
     extract_ratios.py
     extract_ratios_script.sh
     tests.py

### `axis_convergence.py`
This file contains the iteration algorithm detailed in Hong et. al. (2013). The user calls `iterate` to start the computation:

**```iterate(p, M_last=[1, 1, 1], maxiter=10e2, converge_radius=10e-4)```**

**Input:** 
- `p`: 3-D positions and velocities of each star in the globular clusters for each time step. 
- `M_last`: The eigenvalues of the previous frame for optimization. (default: `[1, 1, 1]`)
- `maxiter`: the maximum number of iterations before the algorithm times out (default: `10e2`)
- `converge_radius`: stopping condition for the algorithm


**Output:** 
- `M`: eigenvalues for the cluster's mass matrix
- `evecs`: the eigenvectors of the cluster's mass matrix. Used largely for debugging and visualization of the coordinate system.

### `extract_ratios.py`
This file calls the `iterate` function as described previously and formats the data for later use. To use this script on (for example) the 1.2 data, type in the command line: 

     python extract_ratios.py 1p2

**Input**
- nbody6++ data in the following directory format: `../data/outputs_*p*/conf3s/`

**Output**
- `../data/pickled_data/*p*/M.pkl`: the (ordered) eigenvalues of the cluster's mass matrix in each frame. When unpickled, this will give a 3xN matrix, where N is the number of frames from the nbody6++ data.
- `../data/pickled_data/*p*/T.pkl`: the timestamps of each frame. When unpickled, will give a 1xN matrix, where N is the number of frames from the nbody6++ data.
- `../data/pickled_data/cluster_data.pkl`: data on the cluster to calculate the half-mass relaxation time. When unpickled, will give a list with two values. The first is the number of bodies in the cluster, and the second is the half-mass radius of the cluster. 

### `extract_ratios_script.sh`

This is a simple shell script to automate the extraction process

### `ratios_graphing.py`

