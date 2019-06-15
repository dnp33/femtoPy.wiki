# Diffusion
Diffusion is a module to simulate ambipolar & coupled diffusion in semiconductors.
## Dif
### Grid
Finite difference grid in 1+1d.<br/><br/>
**Arguments:** <br/>
**dt (dz):** temporal (spatial) grid spacing<br/>
**t_min(t_max):** min(max) time of simulation<br/>
**z_min(z_max):** min(max) depth of simulation<br/><br/>
**Member Functions**<br/>
**time:** return array (rather than matrix) with time vector<br/>
**depth:** return array with depth vector<br/>
### Dist
**Arguments:** <br/>
**grid:** FTDT grid<br/>
**d0:** initial density (can be array the same size as the spatial grid or constant)<br/>
**T:** temperature (can be array the same size as the temporal grid or constant)<br/>
**D:** diffusion coefficient (in unit(y)^2/unit(t))<br/>
**\mu:** mobility (in units of unit(y)^2/(V*unit(t))<br/>
**q:** charge (in units of **e**)<br/><br/>
**Member Functions:**<br/>
**n_t:** return the spatially dependent density at the time index (i) provided.<br/>
**n_y:** return the temporally dependent density at the spatial index (i) provided.<br/><br/>
### Mat
**Arguments:**<br/>
**
## Funcs

## Pois