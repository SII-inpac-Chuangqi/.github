# SII-inpac-Chuangqi

DarkSHINE, CEPC Higgs, and LHC — agentic AI workflows, SII (Shanghai Innovation Institute) × INPAC collaboration.

## Repositories

| Repository | Description |
|-----------|------------|
| [darkshine-simulation](https://github.com/SII-inpac-Chuangqi/darkshine-simulation) | Detector simulation & tracking (Geant4 + ACTS + ROOT) |
| [higgs-strange-solver](https://github.com/SII-inpac-Chuangqi/higgs-strange-solver) | H→ss̄ jet tagging — jet_split, event_merge, ONNX inference |
| [benchmark-image](https://github.com/SII-inpac-Chuangqi/benchmark-image) | AlmaLinux 9 Apptainer images: CEPC (801M), LHC (763M), common base |
| [darkshine-analysis](https://github.com/SII-inpac-Chuangqi/darkshine-analysis) | Baseline 1.6 limit setting — signal efficiency & 90% CL exclusion |
| [darkshine-skill](https://github.com/SII-inpac-Chuangqi/darkshine-skill) | Container workflow & runbook (DSimu → DAna → Limit) |

## Quick Start

```bash
# Clone images (Git LFS)
git clone https://github.com/SII-inpac-Chuangqi/benchmark-image.git
cd benchmark-image && git lfs pull

# Run H→ss̄ validation pipeline
apptainer exec --fakeroot --writable-tmpfs cepc-darkshine/cepc-darkshine.sif bash validate_hss.sh

# Clone solver
git clone -b release/dev/SII-build \
  https://github.com/SII-inpac-Chuangqi/higgs-strange-solver.git
```

## H→ss̄ Pipeline

```
MG5 (my_sm, yms=0.096) → Delphes (CEPC_4th) → jet_split → event_merge
  e+e- → ZH, Z → νν, H → ss̄ @ 240 GeV
```

## Links

- DarkSHINE CDR: https://code.ihep.ac.cn/darkshine/CDR
- Simulation source: https://code.ihep.ac.cn/darkshine/darkshine-simulation
