## Overview

QuICC is a fully spectral C++ code that simulates convection driven fluid flows applicable to planetary and stellar interiors in spherical, cylindrical and plane-layer geometries. The code requires transforming the data between physical and spectral space multiple times per step, using FFT, Chebyshev, Worland and Legendre transforms. Our goal for this week is to port a full transform path (i.e., from physical to spectral and back to physical) for a scalar variable as required in a spherical case.

## [Final presentation](https://github.com/fomics/EuroHack18/blob/master/final/a-quicc.pdf)