# Polarisation Calibration

The purpose of polarisation calibration is to calibrate the voltage data against a known polarisation source, such as the VELA pulsar and make sure the polarisation products we receive are correct. There are two stages to this, `polcal` and `apply_polcal`.

## POLCAL
`polcal.py -options`

Main script used to derive proper polarisation calibration solutions by testing current FRB X and Y products against models of known pulsars, i.e. VELA and 1644. 

### Parameters

`params.centre_freq_polcal`

`params.polcal_pa0`

`params.polcal_f0`

`params.polcal_l_model`

`params.polcal_v_model`

`params.polcal_priors`

`params.polcal_peak_w`

`params.polcal_rms_w`

`params.polcal_tN`

`params.polcal_fN`

`params.polcal_guard`

`params.polcal_chanflag`

`params.polcal_cpus`

`params.polcal_live`

`params.polcal_ellipse`


 