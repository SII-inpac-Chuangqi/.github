# SII-inpac-Chuangqi

DarkSHINE, CEPC, and LHC — agentic AI workflows, SII (Shanghai Innovation Institute) × INPAC collaboration.

## Repositories

| Repository | Description |
|-----------|------------|
| [darkshine-simulation](https://github.com/SII-inpac-Chuangqi/darkshine-simulation) | Detector simulation & tracking reconstruction (Geant4 + ACTS + ROOT) |
| [darkshine-analysis](https://github.com/SII-inpac-Chuangqi/darkshine-analysis) | Baseline 1.6 limit setting — signal efficiency & 90% CL exclusion |
| [darkshine-skill](https://github.com/SII-inpac-Chuangqi/darkshine-skill) | Container workflow & runbook (DSimu → DAna → Limit) |

## Quick Start

```bash
# Simulation
git clone https://github.com/SII-inpac-Chuangqi/darkshine-simulation.git
cd darkshine-simulation && git lfs pull

# Analysis
git clone https://github.com/SII-inpac-Chuangqi/darkshine-analysis.git
root -l -q -b plots/Baseline1p6/runLimit.C
```

## Links

- DarkSHINE CDR: https://code.ihep.ac.cn/darkshine/CDR
- Simulation source: https://code.ihep.ac.cn/darkshine/darkshine-simulation
