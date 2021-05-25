The implementation for these functions can be found in `~/lib/axis_convergence.py`

This file contains the iteration algorithm detailed in Hong et. al. (2013) as well as a few different modifications to this algorithm to fit the needs of our analyses. 

### ```extract_ratios(filepath, maxiter, lower_shell=0, upper_shell=1, is_2d=False, is_percentile=False)```

Extracts the best fit eigenvalues of the mass matrices for a given set of particles from a directory NBODY6++ snapshots.

**Input**
- `filepath`: the file path to the directory of snapshots
- `maxiter`: the maximum number of iterations per snapshot
- `lower_shell`: for shell analysis. Specifies the lowest percent to include in analysis. See **`get_stars`** below. (Default=`0`)
- `upper_shell`: for shell analysis. Specifies the highest percent to include in analysis. See **`get_stars`** below. (Default=`1`)
- `is_2d`: flag for 2-dimensional analysis (Default=`False`)
- `is_percentile`: for shell analysis. if `True`, will select particles by mass percentage and not percentage of half mass radius.

**Output**
- `M`: Nx3 matrix of best-fit eigenvalues
- `T`: the time stamp for each eigenvalue (in NBODY units)

### ```iterate(p, M_last=[1, 1, 1], evecs_last=np.identity(3), maxiter=25, converge_radius=10e-4)```

3-D iteration algorithm as described in Hong et. al.

**Input:** 
- `p`: 3-D positions and velocities of each star in the globular clusters for each time step. 
- `M_last`: The eigenvalues of the previous frame for optimization. (default: `[1, 1, 1]`)
- `evecs_last`: The eigenvectors of the previous frame for optimization. (default: 3-D identity matrix)
- `maxiter`: the maximum number of iterations before the algorithm times out (default: `25`)
- `converge_radius`: stopping condition for the algorithm (default: `10e-4`)


**Output:** 
- `M`: eigenvalues for the cluster's mass matrix
- `evecs`: the eigenvectors of the cluster's mass matrix. Used largely for debugging and visualization of the coordinate system.

### ```iterate_2D(p, M_last=[1, 1], evecs_last=np.identity(2), maxiter=25, converge_radius=10e-4)```

modification of the above 3-D iteration algorithm to accommodate 2-D data. 

**Input:** 
- `p`: 2D positions and velocities of each star in the globular clusters for each time step. **note: must be a numpy ndarray**
- `M_last`: The eigenvalues of the previous frame for optimization. (default: `[1, 1, 1]`)
- `evecs_last`: The eigenvectors of the previous frame for optimization. (default: 2-D identity matrix)
- `maxiter`: the maximum number of iterations before the algorithm times out (default: `25`)
- `converge_radius`: stopping condition for the algorithm (default: `10e-4`)


**Output:** 
- `M`: eigenvalues for the cluster's mass matrix
- `evecs`: the eigenvectors of the cluster's mass matrix. Used largely for debugging and visualization of the coordinate system.

### ```get_stars(p, radius=None, lower_shell=0, upper_shell=1)```

Retrieves stars in a radius band between the `lower_shell` and the `upper_shell`. Two ways to get shells: percentage of mass or percentage of radius. 

- **Percentage of mass**: leave `radius` as `None`. e.g. if `lower_shell=0` and the `upper_shell=0.5`, you will get all stars in the half mass radius. 
- **Percentage of radius**: set `radius` as desired. Nominally the half mass radius is used. 

**2D and 3D shell extraction is supported**

**Input**
- `p`: 2D **or** 3D positions and velocities of each star in the globular clusters for each time step. **note: must be a numpy ndarray**
- `radius`: half mass radius of the cluster. Needed if `is_percentile==False`. (Default: `None`)
- `lower_shell`: the lowest percent radius desired in the output (optimally takes values [0, 1])
- `upper_shell`: the highest percent radius desired in the output (optimally takes values [0, 1])

**Output**
- all of the stars within the specified radius

