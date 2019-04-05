# Welcome to the femtoPy wiki!
femtoPy is a set of data analysis & simulation software developed for applications optics, semiconductor physics, and spectroscopy. It is currently under development 100% percent of the time and therefore you should use it at your own risk.

## Header
The header module imports numpy/matplotlib, modifies the default matplotlib style, and has a number of helper functions for dealing with figures

## [THz](https://github.com/dnp33/femtoPy/wiki/THz)
The THz module contains:
* **TDS:** a set of codes for terahertz-time-domain spectroscopy
* **TRTS:** a set of codes for time-resolved-terahertz spectroscopy

## [Diffusion](https://github.com/dnp33/femtoPy/wiki/Diffusion)
* **classes:** class that hold information about material (mobility, temperature, recombination coefficients)
* **functions:** set of functions that build matrices encode various operations (differentiation, recombination, etc.)
* **poisson:** calculate the electric field from charge distributions

## [Optics](https://github.com/dnp33/femtoPy/wiki/THz)
The Optics module contains:
* **Absorption:** simulation of the depth dependent density using a saturation model and monochromatic optical excitation
* **Fresnel:** calculate Fresnel coefficients for the complex reflection & transmission coefficients at a single interface
* **Multilayer:** calculate complex transmission and reflection coefficients from a multilayer structure using scattering matrices
* **PL**: simulate semiconductor PL spectra accounting for photon reabsorption

