# Polarisation Calibration

The purpose of polarisation calibration is to calibrate the voltage data against a known polarisation source, such as the VELA pulsar and make sure the polarisation products we receive are correct. There are two stages to this, `polcal` and `apply_polcal`.

## POLCAL
`polcal.py -options`

Main script used to derive proper polarisation calibration solutions by testing current FRB X and Y products against models of known pulsars, i.e. VELA and 1644. 

### Parameters

`params.centre_freq_polcal` - Central frequency of polarisation calibrator observing band, usually same as FRB.

`params.polcal_pa0` - Polarisation Position Angle (PA) at known reference frequency `f0`.

`params.polcal_f0` - Reference frequency of PA angle.

`params.polcal_l_model` - Known model of stokes `L/I` as a function of frequency for pol calibrator.

`params.polcal_v_model` - Known model of stokes `V/I` as a function of frequency for pol calibrator.

`params.polcal_priors` - Yaml file of priors used for polcal.

`params.polcal_peak_w` - Width in samples of boxcar taken across average pulse profile of pol calibrator centered at peak.

`params.polcal_rms_w` - Width in samples of boxcar taken off-pulse to estimate RMS noise.

`params.polcal_tN` - Number of samples to average over.

`params.polcal_fN` - Number of channels to average over.

`params.polcal_guard` - Width in ms between on-pulse boxcar and off-pulse boxcar.

`params.polcal_chanflag` - String of flagged channels (in MHz).

`params.polcal_cpus` - Number of cpus i.e. walkers for polcal fitting.

`params.polcal_live` - Number of live steps in fitting.

`params.polcal_ellipse` - Toggle ellipticity angle fitting (elliptical polarisation).


 