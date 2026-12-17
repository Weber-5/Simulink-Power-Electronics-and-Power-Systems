# Simulink Models for Power Electronics and Power Systems

I started this repository to document how I learn to build Simulink models and to give students, educators and researchers a collection of open models they can run, inspect and improve. I want each example to answer a specific engineering question, from how switching affects current ripple to how a grid-forming converter responds to a network fault.

**Current status** — The [learning journal](JOURNAL.md), [model guide](models/README.md) and [reference collection](#references) are available. I have not published my own simulation models here yet.

## Where to start

| If you want to study… | Start with… | Try this comparison |
| --- | --- | --- |
| Converter fundamentals | [Converters and rectifiers](#converters-and-rectifiers) | Predict the buck output voltage, then measure its mean and ripple. |
| Digital control | [Inverters and synchronization](#inverters-and-synchronization) | Keep the switching frequency fixed and vary the controller sample time. |
| Grid interaction | [Grid-forming and grid-following control](#grid-forming-and-grid-following-control) | Apply the same load step to both controllers and compare active power and frequency. |
| Transmission and stability | [HVDC](#hvdc-and-modular-multilevel-converters) and [network dynamics](#network-dynamics-and-stability) | Compare the measured oscillation frequency with a prediction from a linear model. |
| Energy systems | [Microgrids](#microgrids-and-storage), [renewables](#wind-and-solar-generation) and [drives](#drives-and-real-time-simulation) | Track energy across electrical, mechanical and storage boundaries. |

## Reusing and improving a model

Each model will have its own folder under [models](models/), with the MATLAB release, required products, initialization steps, test case and expected results. MATLAB, Simulink and any required toolboxes must be obtained separately.

If you find a discrepancy, please open an issue with the model path, commit, MATLAB release, solver settings and a minimal way to reproduce it. For a pull request, include the original and revised results under the same conditions. Contributions that improve documentation, reproduce a result on a different release or identify the limits of a model are welcome.

## References

I used the following projects as references when planning my Simulink studies. I thank their authors and maintainers for making their work available. The study questions are my suggested exercises. Some require adding measurements or changing the test conditions. I have not run or validated every project.

The links point to the original sources. Check each project's license before reusing its files. A dagger (†) marks a project whose license I have not confirmed. Where I adapt a model or script, I will document the source, version, changes and applicable license in that model's folder.

### Converters and rectifiers

| Project | Study exercise |
| --- | --- |
| [Rectifiers and DC–DC converters](https://github.com/MathWorks-Teaching-Resources/Power-Electronics) · MathWorks-Teaching-Resources | Trace the current paths in a bridge rectifier, then compare buck, boost and buck–boost conversion ratios. |
| [Modeling fidelity in Simscape](https://github.com/simscape/Modeling-Power-Electronics-Systems-in-Simscape) · simscape | Compare the speed-oriented and accuracy-oriented buck models at the same operating point. |
| [Single-phase rectifiers](https://github.com/Qscj6/Power-Electronics-Simulations) · Qscj6 | Measure how a smoothing capacitor changes peak diode current. |
| [Boost converter design](https://github.com/yes42d/DC-DC-Boost-Converter-Design-SIMULINK) · yes42d | Predict the inductor current slope in each switching interval. |
| [Closed-loop boost converter](https://github.com/amit-mathukiya/Power-Electronics) · amit-mathukiya | Measure recovery time after a load step. |
| [Closed-loop DC–DC converters](https://github.com/ketan6789/Simulation_of_Closed_Loop_Controlled_DC-DC_Power_Converters) · ketan6789 | Identify the controller limits and test for integrator windup. |
| [Solar model car](https://github.com/mcquerol/dc-dc-converter-simulation-for-solar-model-car) · mcquerol | Separate changes in available solar power from changes in motor load. |
| [Bidirectional solar converter](https://github.com/Anmol-G-K/bidirectional-dcdc-solar) · Anmol-G-K | Check the sign of battery current during charging and discharging. |
| [Converter circuits and controls](https://github.com/simscape/Power-Converter-Circuit-Control-Simscape) † · simscape | Trace how a boost power factor correction controller generates its current reference. |
| [Model-based DC–DC design](https://github.com/mathworks/model-based-design-dc-dc-converter) † · mathworks | Follow a SEPIC design from component selection to simulation. |

### Inverters and synchronization

| Project | Study exercise |
| --- | --- |
| [Single-phase inverter](https://github.com/haliltepedelen/Single-Phase-Inverter-Simulation-with-simulink) · haliltepedelen | Check complementary gate commands across one switching period. |
| [Three-phase inverter](https://github.com/ibrahim739/Matlab-Simulink---DC-AC-Three-Phase-Inverter) · ibrahim739 | Compare phase and line-to-line voltages. |
| [Sinusoidal and space vector PWM](https://github.com/Amrr24/Multi-Level-inverter) · Amrr24 | Compare fundamental voltage at a fixed DC-link voltage. |
| [Five-level inverter](https://github.com/haliltepedelen/5-Level-3-Phase-Inverter-S-mulation-with-Simulink) · haliltepedelen | Map switching states to output voltage levels. |
| [Multilevel H-bridge](https://github.com/saivarshithm/H-Bridge-Multilevel-Inverter-with-SPWM) · saivarshithm | Compare harmonic spectra at equal fundamental voltage. |
| [Grid-connected inverter](https://github.com/Krishna737Sharma/Design-and-Analysis-of-Single-Phase-Grid-Connected-Inverter-Using-MATLAB-Simulink) · Krishna737Sharma | Follow the phase reference and check the direction of active power. |
| [Three-phase PLL](https://github.com/angrram/3ph_pll) · angrram | Test a double second-order generalized integrator under voltage unbalance and a phase jump. |
| [Power systems block library](https://github.com/efantnu/pwrsys-matlab) · efantnu | Check power invariance across reference-frame transformations. |
| [Three-phase IGBT inverter](https://github.com/siinnnaaa/TI-TMS320F28335-Simulink-3Phase-Inverter) · siinnnaaa | Identify which parts of the controller depend on the TI target. |
| [Solar inverter on TI hardware](https://github.com/mathworks/Solar-Inverter-TI-Hardware) † · mathworks | Trace the path from sampled measurements to PWM outputs. |

### Grid-forming and grid-following control

| Project | Study exercise |
| --- | --- |
| [VSC_Lib](https://github.com/l2ep-epmlab/VSC_Lib) · l2ep-epmlab | Start with the grid-following test, compare L and LCL filters in grid-forming operation, then examine the MMC case. |
| [Unified GFM and GFL test cases](https://github.com/Xiaoyang-Wang-TAMU/Unified_GFM_and_GFL_Testcases) · Xiaoyang-Wang-TAMU | Follow one converter, two interacting converters and an IEEE 39-bus network using consistent per-unit bases. |
| [Grid-forming converters](https://github.com/ATayebi/GridFormingConverters) † · ATayebi | Study how the converter connects to the IEEE 9-bus system. |
| [Microgrid droop control](https://github.com/macher627/microgrid-droop-control-simulink) · macher627 | Check whether parallel sources share a load step in proportion to their ratings. |
| [Grid-forming battery](https://github.com/Katzura432/grid-forming-battery-microgrid) · Katzura432 | Compare the frequency nadir and battery power after a sudden load increase. |
| [AC microgrid inverter](https://github.com/sadat013/ac-microgrid-inverter-control) · sadat013 | Locate the current loop, voltage loop and filter in the signal path. |

### Microgrids and storage

| Project | Study exercise |
| --- | --- |
| [Low-voltage DC microgrid](https://github.com/openenergyprojects/SimplifiedDCMicrogridModel) · openenergyprojects | Measure DC bus recovery after a load change. |
| [Microgrid battery charging](https://github.com/Haimavatinandan2004Pati/Micro-Grid-Modelling-and-Simulation) · Haimavatinandan2004Pati | Account for grid, load and battery power at a common measurement boundary. |
| [Battery converter](https://github.com/kedd123/Microgrid-MATLAB-Simulink) · kedd123 | Identify the converter signals needed to replace the battery model. |
| [Off-grid solar and storage](https://github.com/yousef-alhamarnah/Off-Grid-PV-Battery-Microgrid-Simulink) · yousef-alhamarnah | Check state-of-charge limits during a fall in irradiance. |
| [Microgrid in Simscape](https://github.com/simscape/Microgrid-Simscape) † · simscape | Trace how local converter control interacts with supervisory decisions. |
| [Hybrid PV and battery system](https://github.com/iamsujitt/PV-Battery-Hybrid-Power-System) · iamsujitt | Integrate net battery power and compare it with the change in stored energy. |
| [Residential solar power](https://github.com/Hirusha785/Solar-power-generation-for-home-using-MATLAB-Simulink) · Hirusha785 | Compare the generation profile against household demand. |
| [Solar EV charging station](https://github.com/Mohit102006/Solar-EV-Charging-Station-Matlab-Simulink) · Mohit102006 | Find which constraint limits charging power. |

### HVDC and modular multilevel converters

| Project | Study exercise |
| --- | --- |
| [Half-bridge and full-bridge MMCs](https://github.com/zhzhsven/hb-fb-mmc-voltage-limit-comparison) · zhzhsven | Compare voltage limits at the submodule, arm and converter levels. |
| [MMC solid-state transformer](https://github.com/mnansary/matSSTMMC) · mnansary | Track energy stored in the converter arms. |
| [MMC with isolated DC–DC stages](https://github.com/Guodongge233/sst-mmc-isop-dab-baseline) · Guodongge233 | Check voltage sharing at series inputs and current sharing at parallel outputs. |
| [HVDC transmission](https://github.com/KUMNEGER-SINTAYEHU/HVDC-System-Simulation-using-MATLAB-Simulink) · KUMNEGER-SINTAYEHU | Identify the converter topology and reconcile sending-end power with receiving-end power and losses. |
| [VSC-HVDC fault classification](https://github.com/intmushfiq/Fault-Classification-in-VSC-HVDC-System) · intmushfiq | Check the relationship between fault timing, measurement windows and labels. |

### Network dynamics and stability

| Project | Study exercise |
| --- | --- |
| [Simplus Grid Tool](https://github.com/Future-Power-Networks/Simplus-Grid-Tool) · Future-Power-Networks | Compare oscillation frequencies from a linear model with a time-domain response. |
| [IEEE 39-bus system with inverter-based resources](https://github.com/Xiaoyang-Wang-TAMU/IEEE39BusSystemwithIBR) · Xiaoyang-Wang-TAMU | Compare frequency nadir and primary response under the same generation loss. |
| [WTD Library](https://github.com/JakubOsmic/WTD-Library) · JakubOsmic | Measure voltage recovery after a three-phase fault in a twelve-bus example. |
| [Four-bus Simscape exercises](https://github.com/mesh-iit/training-simscape-4bars) · mesh-iit | Identify the new network constraint introduced at each step. |
| [Load flow studies](https://github.com/mcquerol/load-flow-studies) · mcquerol | Check power balance across a three-winding transformer. |
| [Distributed generation fault detection](https://github.com/Venom893/DG-Fault-Detection) · Venom893 | Vary fault resistance and record the detection threshold. |
| [Combined-cycle power plant](https://github.com/sindidislam/ashuganj-450mw-ccpp-power-system-analysis) · sindidislam | Check steady-state initialization before a generator trip. |
| [IEEE 9-bus voltage control](https://github.com/Rajubahardar/ieee9-td3-voltage-control) · Rajubahardar | Establish a conventional voltage-control baseline for comparison. |
| [Renewable energy integration](https://github.com/simscape/Renewable-Energy-Integration-Simscape) † · simscape | Inspect the PRBS admittance scan and HVDC frequency scan examples. |
| [Impedance measurement](https://github.com/mathworks/Impedance-measurement-using-frequency-response-estimation) † · mathworks | Compare frequency response estimates with a linearized model at the same operating point. |
| [Data center electrical infrastructure](https://github.com/simscape/Data-Center-Simscape) · simscape | Study how load aggregation affects the distribution network. |

### Wind and solar generation

| Project | Study exercise |
| --- | --- |
| [Doubly fed induction generator](https://github.com/chenxingqiang/dfig-wind-power) · chenxingqiang | Track stator and rotor power separately. |
| [Permanent magnet synchronous generator](https://github.com/CristeaValentin/Model-Based-Design-of-a-Permanent-Magnet-Synchronous-Generator-Wind-Turbine) · CristeaValentin | Compare mechanical and electromagnetic torque during acceleration. |
| [Wind generation models](https://github.com/Sayandip-Paul/wind-power-generation) · Sayandip-Paul | Check how generator ratings and per-unit bases are chosen. |
| [Variable-speed wind turbine](https://github.com/zhzenith/variable-speed-pitch-regulated-wind-turbine-by-Simulink) · zhzenith | Compare operation below and above rated wind speed. |
| [Wind turbine control lab](https://github.com/Mic-hydro/wind-turbine-control-lab) · Mic-hydro | Examine power regulation in high winds. |
| [Wind generator converters](https://github.com/Shubhanflash22/Power-electronic-convertors-in-wind-generators) · Shubhanflash22 | Trace a wind disturbance through the converter to the DC link. |
| [PV maximum power point tracking](https://github.com/iamsujitt/pv-mppt-simulink) · iamsujitt | Measure tracking efficiency after an irradiance step. |
| [MPPT comparison case](https://github.com/bob3214y3/Mppt-system) · bob3214y3 | Compare steady-state oscillation at a matched sample rate. |
| [PV processor-in-the-loop simulation](https://github.com/chater-marzougui/Real-Time-Simulation-of-Photovoltaic-Panel-Performance-Using-Processor-in-the-Loop-Matlab) · chater-marzougui | Estimate the effect of execution delay on the control loop. |

### Drives and real-time simulation

| Project | Study exercise |
| --- | --- |
| [Direct torque control](https://github.com/GasserElAzab/Enhancement-of-direct-torque-control-of-three-phase-induction-motor) · GasserElAzab | Compare torque ripple and flux estimation in an induction motor. |
| [Permanent magnet motor control](https://github.com/jonathan-obredor/PMSM-Controller-Simulink) · jonathan-obredor | Separate the current, speed and position loops. |
| [Power factor correction and field-oriented control](https://github.com/mathworks/PFC_FOC_Microchip) · mathworks | Map control tasks to their sampling periods. |
| [DC motor state feedback](https://github.com/simorxb/DC-Motor-State-Feedback-Control-Offset-Free) · simorxb | Measure steady-state error under a constant load disturbance. |
| [C2000 motor control](https://github.com/SimonTao0831/TI-C2000-motor-control) · SimonTao0831 | Check the sampling and quantization assumptions. |
| [FPGA hardware-in-the-loop buck converter](https://github.com/thej-alt/fpga-hil-dcdc-buck-converter) · thej-alt | Compare fixed-point range with expected peak current. |
| [Fast electrical simulations](https://github.com/simscape/FastElectricalSimulations) † · simscape | Study the trade-off between switching detail and simulation time. |
| [Motor controller design](https://github.com/mathworks/Design-motor-controllers-with-Simscape-Electrical) † · mathworks | Relate back EMF to the motor model and speed estimate. |
| [Real-time simulation templates](https://github.com/mathworks/slrt-power-electronics-templates) † · mathworks | Identify the fixed-step execution budget. |
| [Hybrid electric vehicle](https://github.com/mathworks/Simscape-Hybrid-Electric-Vehicle-Model) † · mathworks | Inspect interfaces between battery and drive models. |

### Additional MathWorks resources

- [Design of a Monopolar LCC-HVDC Transmission System](https://www.mathworks.com/matlabcentral/fileexchange/183721-design-of-a-monopolar-lcc-hvdc-transmission-system) — Examine constant-current and extinction-angle control in a twelve-pulse system.
- [Simscape Electrical examples](https://www.mathworks.com/help/simscape-electrical/examples.html) — Look for distance relay protection and phasor-mode simulation examples.

## License

My original models, scripts and documentation are available under the [MIT License](LICENSE). You may use, modify and redistribute them with the copyright and license notice. Third-party material remains subject to its own terms.
