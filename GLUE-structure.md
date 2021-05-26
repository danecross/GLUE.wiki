

# data
This is an empty directory to place your data for analysis

# lib
This is where all of the useful functions reside:

### `axis_convergence.py`
Implements the convergence code as described in [Hong et. al.](https://arxiv.org/ct?url=https%3A%2F%2Fdx.doi.org%2F10.1093%2Fmnras%2Fstt099&v=00be001b)

Documentation [here](https://github.com/danecross/GLUE/wiki/Axis-Convergence-Documentation)

### `constant_density_shells.py`
Calculates eigenvalues for constant-density shells, to be used to test validity of constant-contour finding algorithms.

Documentation [here](https://github.com/danecross/GLUE/wiki/Shell-Analysis-Documentation)
### `ellipse_functions.py`
Some basic ellipse functions used in the above scripts

Documentation [here](https://github.com/danecross/GLUE/wiki/Ellipse-Functions-Documentation)

### `nbody6pp_out.py`
Script to extract data from NBODY6++ outputs. Written by [Vaclav Pavlik](https://www.astro.indiana.edu/faculty/pavlik.shtml)

### `plotting_aid.py`
Basic plotting of eigenvectors along with their respective lengths. Used in testing and data visualization.

Documentation [here](not.yet)

### `snapshot_analysis.py`


Documentation [here](not.yet)

# scripts

example scripts 

# tests

Some basic tests to show how these functions work

### `test_basic.py`

Tests [Hong et. al.](https://arxiv.org/ct?url=https%3A%2F%2Fdx.doi.org%2F10.1093%2Fmnras%2Fstt099&v=00be001b)'s algorithm for proof of concept. When run, it will generate a generic ellipsoidal distribution and will calculate the axis ratio. If the tests run without error, message "tests successful" will print.

### `test_2D_iterate.py`

Tests the 2-dimensional alteration of [Hong et. al.](https://arxiv.org/ct?url=https%3A%2F%2Fdx.doi.org%2F10.1093%2Fmnras%2Fstt099&v=00be001b)'s algorithm. When run, it will generate a generic elliptical distribution and will calculate the axis ratio. If the tests run without error, message "tests done" will print.

### `test_2D_iterate.py`

Tests similarly to the above, but will output visualizations of the outputs. Visualizations can be found in `~/tests/iterate_test_pngs`. The "correct" outputs are in the github under this path.

### `test_cds_basic.py`

to run this test:

```
cd tests/
python test_cds_basic.py [num_stars]
```

This will run 7 tests with 7 visual outputs in `~/tests/cds_test_pngs`. The "correct" outputs are in the github under this path. 

### `test_cds_rotated.py`

to run this test:

```
cd tests/
python test_cds_rotated.py [num_stars]
```

This will run tests similar to the basic cds tests, just with rotated ellipses for cuts. Notably, there is an extra test for an inner ellipse which is rotates, analysis follows. 

### `test_ellipse_functions.py`

This tests the basic ellipse functions used throughout this code. A successful run prints nothing.

### `test_plotting_aid.py`

This tests the plotting aid. The visual outputs are under `~/tests/plotting_tests/`. The "correct" outputs are in the github under this path. 