# Downloading and Initializing
- [LIZARD github](https://github.com/pec27/lizard)
- prerequisites:
     - LIZARD repo should be in your `$PYTHONPATH`
     - You also have to download [this repository](https://github.com/Lowingbn/iccpy) and put it in your `$PYTHONPATH`

# How the Examples Work

The main function that is called is `displace` which is defined in `lizard/lizard.py`:

```
displace(a, omegaM, omegaL, omegab, H0, boxsize, disp_file, uni_pts, uni_sizes, out_file='out/particles.dat', dm_only=False, log=sys.stdout, boost_file=None, boost_grid_repeats=None)
```

- `a`:

- `omegaM`: mass fraction 

- `omegaL`: dark energy fraction

- `omegab`: z=0 baryon fraction

- `H0`: Hubble parameter

- `boxsize`: size of the box you're simulating (units: Mpc/h)

- `disp_file`: directory you want to store the grid outputs in

- `uni_pts`: ndarray of uniform density box

- `uni_sizes`: (dimensions?) of the uniform density box

- `out_file`: path/name of the output file that contains velocities, masses, and positions (default=`'out/particles.dat'`)

- `dm_only`: flag for dark matter only simulation or dark matter + gas (default=`False`)

- `log`: sets log level

- `boost_file`: 

- `boost_grid`:

#### Outputs
