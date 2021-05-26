
The implementation can be found in `~/lib/constant_density_shells.py`

This portion of the code determines if a shell of (2D) data is constant density. Since shells can be any odd shape, calculating the exact expected eigenvalues of a constant density shell can get very complicated. Instead, we create a shell of constant density with the same dimensions and find the eigenvalues and vectors of the distribution. Then we can compare to the data shell to determine if it's consistent with a constant density shell.

There is only one function call required to retrieve the eigenvalues/eigenvectors of a constant-density shell:

### ```constant_density_eigs(lower_ellipse, upper_ellipse, num_stars)```

Extracts the best fit eigenvalues of the mass matrices for a constant density ellipse, with density `num_stars`/(area of shape). If the ellipses are rotated, the angle alpha can be added to the `lower_ellipse` or `upper_ellipse` argument as shown below.

**Input**
- `lower_ellipse`: (semi-major length, semi-minor length, **alpha**) for the inner ellipse (`tuple`) [**alpha is optional**]
- `upper_ellipse`: (semi-major length, semi-minor length, **alpha**) for the outer ellipse (`tuple`) [**alpha is optional**]
- `num_stars`: number of stars in the shell. This will determine how dense the shape is. The more dense, the more accurate the results, but also the slower the calculation (`int`)

**Output**
- `M`: list of best-fit eigenvalues (Mx, My, Mz)  (`list`)
- `evecs`: list of best-fit eigenvectors (Vx, Vy, Vz)   (`2D list`)
