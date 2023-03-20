# [beamform](https://github.com/askap-craco/CELEBI/tree/main/beamform)
This directory contains code files related to beamforming and obtaining high time-resolution data products

### [.deripple_coeffs/ADE_R6_OSFIR.mat](https://github.com/askap-craco/CELEBI/blob/main/beamform/.deripple_coeffs/ADE_R6_OSFIR.mat)
This file contains the hard-coded deripple coefficients used in `deripple.py` (§4.1.4).

### [craftcor_tab.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/craftcor_tab.py)
This script has two modes: Coherent (§4.1.2) and incoherent (§3.1.1). The coherent mode loads the voltages for a particular antenna and polarisation and performs:
1. Beamforming: the application of per-antenna time delays to account for the difference in signal arrival times due to the geometry of antennas and hardware signal propagation delays
2. PFB inversion: undoing the coarse channelisation performed by hardware before the voltages are recorded to obtain a single complex fine spectrum per polarisation per antenna
3. Calibration: the application of per-antenna bandpass calibration solutions, obtained during burst localisation, to the fine spectra

The incoherent mode loads the voltages for a particular antenna and polarisation into coarse-resolution (dt = 1 ms, df = 1 MHz) dynamic spectrum.

### [deRM.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/deRM.py)
Work in progress, currently unused.

### [dedisperse.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/dedisperse.py)
Performs coherent dedispersion on a complex fine spectrum (§4.1.6).

### [deripple.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/deripple.py)
Applies deripple coefficients to a complex fine spectrum (§4.1.5).

### [do_npy2fil.sh](https://github.com/askap-craco/CELEBI/blob/main/beamform/do_npy2fil.sh)
Work in progress, currently unused.

### [dynspecs.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/dynspecs.py)
Takes in X and Y high-time resolution complex time series and calculates Stokes I, Q, U, and V time series and dynamic spectra (§4.1.8).

### [generate_deripple.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/generate_deripple.py)
Interpolates the hard-coded deripple coefficients to the appropriate data length (§4.1.4)

### [htr2binconfig.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/htr2binconfig.py)
Work in progress, currently unused.

### [ifft.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/ifft.py)
Inverse Fourier transforms fine spectra to obtain high-time resolution time series (§4.1.7).

### [mjd_prof.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/mjd_prof.py)
Work in progress, currently unused.

### [npy2fil.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/npy2fil.py)
Work in progress, currently unused.

### [opt_DM.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/opt_DM.py)
Work in progress, currently unused.

### [parse_aips.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/parse_aips.py)
Utilities for `craftcor_tab.py` for reading AIPS calibration solutions.

### [plot.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/plot.py)
Plots dynamic spectra and generates dynamic spectra cropped to time around the FRB peak for a more convenient dataset than the full 3.1s-duration data (§4.3).

### [polcal.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/polcal.py)
Determines polarisation calibration solutions from polarisation calibrator dynamic spectra (§4.2).

### [sum.py](https://github.com/askap-craco/CELEBI/blob/main/beamform/sum.py)
Sums fine spectra across antennas (§4.1.3).