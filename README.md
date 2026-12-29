# Miguel Dovale

### Experimental physicist turned modeling & simulation engineer

I write scientific software for modeling physics, optics, signals, and sensors.

Currently in industry. Previously:

- **University of Arizona**, Tucson, USA
- **Max Planck Institute for Gravitational Physics**, Hannover, Germany
- **University of Birmingham**, Birmingham, UK
- **National Physical Laboratory**, London, UK

Most of my code lives behind closed doors. Here you'll find my personal projects.

[ORCID](https://orcid.org/0000-0002-6300-5226) · [PyPI](https://pypi.org/user/mdovale/) · [LinkedIn](https://www.linkedin.com/in/miguel-dovale)

[SpecKit](https://github.com/mdovale/SpecKit) estimates spectra on a logarithmic frequency axis, with an analytic error and an empirical error on every bin. [Documentation](https://mdovale.github.io/SpecKit/).

```bash
pip install speckit
```

[DeepFMKit](https://github.com/mdovale/DeepFMKit) is described in [*Computer Physics Communications* **319**, 109934 (2026)](https://doi.org/10.1016/j.cpc.2025.109934).

## Projects

### 🔬 Precision measurement

- [mdovale/SpecKit](https://github.com/mdovale/SpecKit): A Python toolkit for dynamic-resolution spectral analysis
- [mdovale/DeepFMKit](https://github.com/mdovale/DeepFMKit): A Python toolbox for simulating and analyzing Deep Frequency Modulation Interferometers
- [mdovale/RingDownAnalysis](https://github.com/mdovale/RingDownAnalysis): Frequency and quality factor estimation of exponentially decaying sinusoids
- [mdovale/synctools](https://github.com/mdovale/synctools): Python tools for synchronization of multi-channel data streams via null combinations
- [mdovale/LoopKit](https://github.com/mdovale/LoopKit): A Python library for modeling, analyzing, and simulating feedback control loops
- [mdovale/pysrim](https://github.com/mdovale/pysrim): Lite version of pysrim with a few extensions

### ⚙️ Computation

- [mdovale/Sagitta](https://github.com/mdovale/Sagitta): Differentiable, GPU-native optical simulation engine and lens optimizer
- [mdovale/metal-path-tracer](https://github.com/mdovale/metal-path-tracer): A Metal path tracer for Apple Silicon

### 🎛️ Instrumentation

- [mdovale/mokutools](https://github.com/mdovale/mokutools): Liquid Instruments Moku:Lab and Moku:Pro phasemeter data analysis
- [mdovale/redpitaya-spi-daq](https://github.com/mdovale/redpitaya-spi-daq): Red Pitaya DAQ that reads an external ADC over SPI, streams it live, and plots it
- [mdovale/rp_ads1278](https://github.com/mdovale/rp_ads1278): Red Pitaya ↔ ADS1278
- [mdovale/rpll](https://github.com/mdovale/rpll): Red Pitaya phase-locked loop
- [mdovale/rpll_client](https://github.com/mdovale/rpll_client): Red Pitaya phase-locked loop client
- [mdovale/rpll_server](https://github.com/mdovale/rpll_server): Red Pitaya phase-locked loop server
- [mdovale/wavemeter_readout](https://github.com/mdovale/wavemeter_readout): Real-time wavemeter readout over GPIB, with CSV logging and an optional live plot

### 🧰 Utilities

- [mdovale/sealwrap](https://github.com/mdovale/sealwrap): Seal it, wrap it, ship it
- [mdovale/shell-utils](https://github.com/mdovale/shell-utils): A collection of handy shell functions for everyday dev work
- [mdovale/grimoire](https://github.com/mdovale/grimoire): Portable skills for agents

### 🌐 Web

- [mdovale/slates_site](https://github.com/mdovale/slates_site): Slates Scratchpad official site
- [mdovale/vhdl_manual_site](https://github.com/mdovale/vhdl_manual_site): VHDL Manual official site
- [mdovale/lasso-web](https://github.com/mdovale/lasso-web)
- [mdovale/mikedovale.com](https://github.com/mdovale/mikedovale.com): Little personal website project mikedovale.com

Photography: [migueldovale.com](https://www.migueldovale.com/)

## Papers

- *The SpecKit python package: A toolkit for dynamic-resolution spectral analysis*. Manuscript in preparation. [GitHub](https://github.com/mdovale/paper-2026-speckit)
- *Hexagon-2: A qualification testbed for the LISA phase-metrology flight hardware*. [GitHub](https://github.com/mdovale/paper-2026-lisa-hexagon-2) [DOI](https://doi.org/10.1103/285h-jw21)
- *The DeepFMKit Python package: A toolbox for simulating and analyzing deep frequency modulation interferometers*. [GitHub](https://github.com/mdovale/paper-2025-deepfmkit) [DOI](https://doi.org/10.1016/j.cpc.2025.109934) [arXiv](https://arxiv.org/abs/2508.11195)
- *Fundamental limitations of absolute ranging via deep frequency modulation interferometry*. [GitHub](https://github.com/mdovale/paper-2025-limits-absolute-ranging-dfmi) [DOI](https://doi.org/10.1103/ws8k-sd58) [arXiv](https://arxiv.org/abs/2507.23183)
- *Complete Catalog of Laser Locking Configurations for LISA*. [GitHub](https://github.com/mdovale/paper-2025-lisa-laser-locking-catalog) [DOI](https://doi.org/10.1103/4xbx-4dz4) [arXiv](https://arxiv.org/abs/2505.22406)
- *Frequency planning for LISA*. [GitHub](https://github.com/mdovale/paper-2024-lisa-frequency-plan) [DOI](https://doi.org/10.1103/PhysRevD.110.042002) [arXiv](https://arxiv.org/abs/2407.10621)
- *Single-Element Dual-Interferometer for Precision Inertial Sensing: Sub-Picometer Structural Stability and Performance as a Reference for Laser Frequency Stabilization*. [GitHub](https://github.com/mdovale/paper-2023-single-element-dual-interferometer) [DOI](https://doi.org/10.3390/s23249758) [arXiv](https://arxiv.org/abs/2310.01078)
- *2·10⁻¹³ fractional laser frequency stability with a 7-cm unequal-arm Mach-Zehnder interferometer*. [GitHub](https://github.com/mdovale/paper-2023-unequal-arm-mach-zehnder-interferometer) [DOI](https://doi.org/10.1103/PhysRevApplied.20.024078) [arXiv](https://arxiv.org/abs/2308.11325)
- *On-axis Optical Bench for Laser Ranging Instruments in future gravity missions*. [GitHub](https://github.com/mdovale/paper-2022-on-axis-laser-ranging-interferometer) [DOI](https://doi.org/10.3390/s22052070) [arXiv](https://arxiv.org/abs/2202.00976)
- *Single-element dual-interferometer for precision inertial sensing*. [GitHub](https://github.com/mdovale/paper-2020-single-element-dual-interferometer) [DOI](https://doi.org/10.3390/s20174986) [arXiv](https://arxiv.org/abs/2008.05602)
- *Tracking length and differential wavefront sensing signals from quadrant photodiodes in heterodyne interferometers with digital phase-locked loop readout*. [GitHub](https://github.com/mdovale/paper-2020-differential-wavefront-sensing-readout) [DOI](https://doi.org/10.1103/PhysRevApplied.14.054013) [arXiv](https://arxiv.org/abs/2005.00003)
- *Optical suppression of tilt-to-length coupling in the LISA long-arm interferometer*. [GitHub](https://github.com/mdovale/paper-2020-lisa-TTL-DWS-testbed-tdobs) [DOI](https://doi.org/10.1103/PhysRevApplied.14.014030) [arXiv](https://arxiv.org/abs/2002.05669)
- *Optical Cavities for Optical Atomic Clocks, Atom Interferometry and Gravitational-Wave Detection*. PhD thesis, University of Birmingham. [GitHub](https://github.com/mdovale/thesis-2018-miguel-dovale-phd) [Library](https://etheses.bham.ac.uk/id/eprint/8851/) [Springer](https://doi.org/10.1007/978-3-030-20863-9)
- *Feasibility of near-unstable cavities for future gravitational wave detectors*. [GitHub](https://github.com/mdovale/paper-2018-near-unstable-cavities) [DOI](https://doi.org/10.1103/PhysRevD.97.022001) [arXiv](https://arxiv.org/abs/1711.05177)
- *Fundamental limitations of cavity-assisted atom interferometry*. [GitHub](https://github.com/mdovale/paper-2017-limits-cavities-atom-interferometry) [DOI](https://doi.org/10.1103/PhysRevA.96.053820) [arXiv](https://arxiv.org/abs/1710.02448)
- *Thermal modelling of Advanced LIGO test masses*. [GitHub](https://github.com/mdovale/paper-2017-aligo-thermal-model-test-masses) [DOI](https://doi.org/10.1088/1361-6382/aa6e60) [arXiv](https://arxiv.org/abs/1612.02866)
