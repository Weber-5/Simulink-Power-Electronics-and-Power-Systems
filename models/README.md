# Model guide

No original models have been released yet. Each future example will have a dedicated folder containing the editable model, its dependencies and a short README. Use the following outline when adding a model.

## What does the model demonstrate?

State the engineering question, topology and operating range. Describe the level of detail, assumptions and effects the model omits. Include units, sign conventions and per-unit bases where relevant.

## How can someone reproduce the result?

1. List the tested MATLAB release, required products and any external libraries.
2. Name the entry point and give the exact commands to initialize and run the model from a clean workspace.
3. Record initial conditions, solver, step size or tolerances, controller sample times and switching frequency.
4. Specify the disturbance, its timing and the signals to log.

## What should the reader check?

Provide an expected waveform or numerical value with its units, tolerance and measurement window. Explain how the reference was obtained. Label predictions separately from simulation results and measurements.

For example, a buck converter in ideal continuous conduction should give a mean output voltage close to the duty ratio times the input voltage. Average over complete switching periods after settling. Repeat with a smaller solver step and report how much the mean and peak-to-peak ripple change.

## Where did the model come from?

Credit any source models, papers or data. Include stable links, versions, license notices and a short description of changes. Only include third-party files when their terms allow redistribution.

[Project overview](../README.md) · [Learning journal](../JOURNAL.md)
