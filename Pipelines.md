### [beamform.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/beamform.nf)
Processes and workflow related to beamforming and producing high-time resolution data products (§4).

![beamform](https://github.com/askap-craco/CELEBI/blob/main/docs/beamform.png)

### [calibration.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/calibration.nf)
Processes related to calibration and imaging.

### [correlate.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/correlate.nf)
Processes and workflow related to correlating voltages into visibilities.

![correlate](https://github.com/askap-craco/CELEBI/blob/main/docs/correlate.png)

### [flagging.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/flagging.nf)
Proccesses for flagging data.

### [localise.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/localise.nf)
Proccesses related to localisation.

### [main.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/main.nf)
Main workflow.

![main](https://github.com/askap-craco/CELEBI/blob/main/docs/main.png)

### [process_flux_cal.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/process_flux_cal.nf)
Workflow for processing flux calibrator data.

![fluxcal](https://github.com/askap-craco/CELEBI/blob/main/docs/fluxcal.png)

### [process_frb.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/process_frb.nf)
Workflow and processes for processing FRB data.

![FRB](https://github.com/askap-craco/CELEBI/blob/main/docs/FRB.png)

### [process_pol_cal.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/process_pol_cal.nf)
Workflow for processing polarisation calibrator data.

![polcal](https://github.com/askap-craco/CELEBI/blob/main/docs/polcal.png)

### [utils.nf](https://github.com/askap-craco/CELEBI/blob/main/pipelines/utils.nf)
Utility processes used across the entire pipeline. Currently only has `create_empty_file`, which is used to make certain file channels optional throughout CELEBI.