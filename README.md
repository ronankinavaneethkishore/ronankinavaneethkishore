# R. Navaneeth Kishore

Electrical and Electronics Engineering student at JNTU-GV, Vizianagaram · [@ronankinavaneethkishore](https://github.com/ronankinavaneethkishore)

I like questions that can be checked with a hand calculation and a few lines of code. My current interests are power quality, control systems and sensor-based classroom automation.

## [PhasorBench](https://github.com/ronankinavaneethkishore/phasorbench)

**Can all three phase voltages measure 230 V while the system is unbalanced?**

![Three voltage waveforms and a phasor diagram for a simulated phase-angle error](phasorbench.png)

With phase B shifted from −120° to −108°, the three RMS readings stay equal. The ratio of negative- to positive-sequence voltage rises to about 7%. PhasorBench lets you change the angle and check the result.

- [Try the worked exercise](https://github.com/ronankinavaneethkishore/phasorbench/blob/main/docs/lab.md) using the included synthetic recordings.
- [Inspect the equations](https://github.com/ronankinavaneethkishore/phasorbench/blob/main/docs/method.md) behind the phasor and harmonic estimates.
- [Check a CSV export](https://github.com/ronankinavaneethkishore/phasorbench/blob/main/docs/regression.md) against expected values in a repeatable test.

The project is an educational prototype developed with AI assistance. I welcome independently calculated examples and anonymised simulator exports, especially cases where the result differs from what you expected.


## More electrical engineering labs

Download a project as a ZIP, extract it and open `index.html` to try the examples offline. Each lab includes source code and automated tests.

- [TraceForge](https://github.com/ronankinavaneethkishore/traceforge) — Three-phase waveform generator for repeatable voltage dip and harmonic experiments with PhasorBench.
- [RoomReplay](https://github.com/ronankinavaneethkishore/roomreplay) — Classroom occupancy, lighting and fan control simulator with sensor fault replay.
- [MeshSlate](https://github.com/ronankinavaneethkishore/meshslate) — AC circuit solver with modified nodal analysis and frequency sweeps.
- [LoopCanvas](https://github.com/ronankinavaneethkishore/loopcanvas) — PID control simulator with saturation, delay and integrator clamping.
- [ScanSketch](https://github.com/ronankinavaneethkishore/scansketch) — PLC scan simulator with timer, counter and binary signal traces.
- [DispatchLite](https://github.com/ronankinavaneethkishore/dispatchlite) — Battery scheduling simulator for comparing tariffs and storage losses.
