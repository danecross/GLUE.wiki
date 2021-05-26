This is a little library of useful ellipse functions. The implementation for these functions can be found in `~/lib/ellipse_functions.py`

### ```polar_to_cartesian(r, theta)```

Converts polar coordinates to cartesian (plottable) coordinates

**Input**
- `r`: radius (`float`)
- `theta`: polar angle from the x-axis (`float`)

**Output**
- `x`: x-coordinate
- `y`: y-coordinate

### ```eccentricity(a, b)```

Calculates the eccentricity of an ellipse given a semi-major and semi-minor axis

**Input**
- `a`: semi-major axis (`float`)
- `b`: semi-minor axis (`float`)

**Output**
- `e`: eccentricity

### ```r(theta, a, b, alpha=0)```

returns the distance from the origin for a point on an ellipse and angle theta from x-axis with (semi-major, semiminor) = (a, b) and semi-major's angle from the x-axis alpha.

**Input**
- `theta`: angle from the +x-axis (`float`)
- `a`: semi-major axis (`float`)
- `b`: semi-minor axis (`float`)
- `alpha`: (optional) the angle the semi-major axis makes with the x-axis. (default: `0`)

**Output**
- `r`: distance from the origin on an ellipse at angle theta from +x-axis

### ```basic_ellipse_cut(p, lower_ellipse, diff)```

cuts out all stars within lower_ellipse (with semi-major axis a) and all stars outside of the ellipse that has semi-major axis a' = a + diff but the SAME eccentricity

**Input**
- `p`: data to cut (`numpy nd-array`)
- `lower_ellipse`: (semi-major axis, semi-minor axis) (`tuple`)
- `diff`: difference in the semi-major axes (`float`)

**Output**
- `ellipse_cut`: cut of data between the two specified ellipses

### ```ellipse_cut(p, lower_ellipse, upper_ellipse, center=(0,0))```

cuts out all stars within lower_ellipse (with semi-major axis a) and all stars outside of the ellipse that has semi-major axis a' = a + diff but DIFFERENT eccentricity

**Input**
- `p`: data to cut (`numpy nd-array`)
- `lower_ellipse`: (semi-major axis, semi-minor axis, **alpha**) of inner ellipse (`tuple`) [**alpha is optional**] 
- `upper_ellipse`: (semi-major axis, semi-minor axis, **alpha**) of outer ellipse (`tuple`) [**alpha is optional**]
- `center`: (optional) the offset of the cut from the center (default: `(0,0)`)

**Output**
- `ellipse_cut`: cut of data between the two specified ellipses

### ```evals_const_density_full(a, b)```

Finds the eigenvalues of the mass matrix for an ellipse of the given dimensions. Assumes constant density.

**Input**
- `a`: semi-major axis (`float`)
- `b`: semi-minor axis (`float`)

**Output**
- `M`: eigenvalues of the shape [Mx, My]

### ```evals_constant_density_shell(lower_ellipse, upper_ellipse)```

Finds the eigenvalues of the mass matrix for a shell of the given dimensions. Assumes constant density

**Input**
- `lower_ellipse`: (semi-major axis, semi-minor axis) of inner ellipse (`tuple`)
- `upper_ellipse`: (semi-major axis, semi-minor axis) of outer ellipse (`tuple`)

**Output**
- `M`: eigenvalues of the shape [Mx, My]



