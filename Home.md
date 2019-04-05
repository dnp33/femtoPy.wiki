# Welcome to the femtoPy wiki!
femtoPy is a set of data analysis & simulation software developed for applications optics, semiconductor physics, and spectroscopy. It is currently changing constantly; you should use it at your own risk.

## Header
The header module imports numpy/matplotlib, modifies the default matplotlib style, and has a number of helper functions for dealing with figures

## [THz](https://github.com/dnp33/femtoPy/wiki/THz)
The THz module contains:
* **[TDS](https://github.com/dnp33/femtoPy/wiki/THz#TDS)<br />:** a set of codes for terahertz-time-domain spectroscopy
* **[TRTS](https://github.com/dnp33/femtoPy/wiki/THz#TRTS)<br />:** a set of codes for time-resolved-terahertz spectroscopy

## [Diffusion](https://github.com/dnp33/femtoPy/wiki/Diffusion)
* **[Classes](https://github.com/dnp33/femtoPy/wiki/Diffusion#Classes)<br />:** class that hold information about material (mobility, temperature, recombination coefficients)
* **[Functions](https://github.com/dnp33/femtoPy/wiki/Diffusion#Functions)<br />:** set of functions that build matrices encode various operations (differentiation, recombination, etc.)
* **[poisson](https://github.com/dnp33/femtoPy/wiki/Diffusion#poisson)<br />:** calculate the electric field from charge distributions

## [Optics](https://github.com/dnp33/femtoPy/wiki/THz)
The Optics module contains:
* **[Absorption](https://github.com/dnp33/femtoPy/wiki/Optics#Absorption)<br />:** simulation of the depth dependent density using a saturation model and monochromatic optical excitation
* **[Fresnel](https://github.com/dnp33/femtoPy/wiki/Optics#Fresnel)<br />:** calculate Fresnel coefficients for the complex reflection & transmission coefficients at a single interface
* **[Multilayer](https://github.com/dnp33/femtoPy/wiki/Optics#Multilayer)<br />:** calculate complex transmission and reflection coefficients from a multilayer structure using scattering matrices
* **[PL](https://github.com/dnp33/femtoPy/wiki/Optics#PL)<br />**: simulate semiconductor PL spectra accounting for photon reabsorption

