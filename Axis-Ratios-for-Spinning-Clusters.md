This part of the project focuses on recreating the results of Hong et. al. (2013). Specifically, the goal is to determine if a dark matter halo with a cored profile will change the axis ratio evolutions shown in figure 3 of the paper.

The basic structure of this directory is as follows:
## Data
This is where all of the data from the nbody6++ runs are stored, as well as the processed data from each run. Accordingly, there are two folders:

     outputs_*
     pickled_data

- The `outputs_*` folders are the raw data from the nbody6++ runs. I ran tests for rotational velocities 1.2, 0.6, and 0.3
- The `pickled_data` folder has 

## Plots

These are the plots of the axis ratio results. `plotted_ratios.png` is a 1x3 panel of all of the ratios together and `*_analysis.png` are the individual measurements and resulting ratios.

## Scripts
The scripts used for the analysis are the following:

     axis_convergence.py
     extract_ratios_script.sh
     ratios_graphing.py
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