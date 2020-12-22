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


