This page contains an abridged overview of CELEBI's code and how it fits together. For a full technical description, see [Scott et al. (2023)](https://arxiv.org/abs/2301.13484), references to which are denoted in this page by a §, e.g. §4.1 is a reference to [Scott et al. (2023)](https://arxiv.org/abs/2301.13484) section 4.1.

CELEBI operates on voltages containing Fast Radio Bursts (FRBs) captured in ASKAP antennas. For each FRB, there are three sets of voltages: the FRB itself, a "flux" calibrator, and a polarisation calibrator. CELEBI correlates these data to produce visibilities and perform interferometric imaging and localisation of the FRB, and inverts ASKAP's polyphase filterbank to produce polarimetric FRB data at ~3 ns time resolution.

CELEBI is composed of Python and Bash code, linked together into a single pipeline with Nextflow. It is split into three major workflows: fluxcal, polcal, and FRB. These are linked by a [main](../tree/main/pipelines/main.nf) workflow, a data-flow diagram (DFD) of which is shown below:

![main](https://github.com/askap-craco/CELEBI/blob/main/docs/main.png)

[fluxcal](https://github.com/askap-craco/CELEBI/tree/main/pipelines/process_flux_cal.nf) produces frequency-dependent complex gain solutions from the “fluxcal” calibrator voltages. These solutions are used in polcal and FRB for imaging and beamforming.

[polcal](https://github.com/askap-craco/CELEBI/tree/main/pipelines/process_pol_cal.nf) produces polarisation calibration solutions that correct for the small delay and leakage between the two nominally orthogonal polarisation bases of the ASKAP antennas from the polarisation calibrator voltages.

[FRB](https://github.com/askap-craco/CELEBI/tree/main/pipelines/process_frb.nf) takes the solutions from the other major workflows and processes the FRB voltages to determine an arcsecond-precision localisation of the FRB and produce a set of high-time resolution polarimetric data.