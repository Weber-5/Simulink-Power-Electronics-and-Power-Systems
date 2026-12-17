# Learning journal

## 2026-12-17 · Sampling and simulation modes

I started with two questions. What happens between samples, and how should I compare the time it takes to run a model?

### Sampling

A zero-order hold takes the current input at a sample instant and holds that value until the next one. A unit delay returns the previous sample. Drawing both outputs for a ramp makes the distinction visible.

For a ramp with slope 1 unit/s, a sample period of 0.1 s and a delay initialized to zero, I expect these values at the sampling instants.

| Time (s) | Sampled ramp | Held output | Output after one unit delay |
| ---: | ---: | ---: | ---: |
| 0.0 | 0.0 | 0.0 | 0.0 |
| 0.1 | 0.1 | 0.1 | 0.0 |
| 0.2 | 0.2 | 0.2 | 0.1 |
| 0.3 | 0.3 | 0.3 | 0.2 |

These are analytical predictions. The next step is to log the three signals in Simulink and check the values at and between sample instants.

### Simulation modes

For a future comparison of Normal, Accelerator and Rapid Accelerator, I will time the first run separately from repeated runs. I will keep the input, solver, tolerances, stop time and logged signals fixed, then compare the outputs before interpreting any speedup.

[Return to the project](README.md)
