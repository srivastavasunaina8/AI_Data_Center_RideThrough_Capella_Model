# Data Center Grid Ride-Through: Capella (Arcadia) model

A model-based systems engineering (MBSE) model of how a large data center should behave when the grid has repeated voltage dips. It is built in [Eclipse Capella](https://mbse-capella.org/) using the Arcadia method, and it compares three designs (A, B, C) on one architecture.

**My role:** I owned the Capella architecture and the FMECA, and pulled together the quantitative analysis (fault tree, simulation, optimization). The project was a four-person team effort.

## The problem

Large data centers can trip off the grid when a voltage dip looks like a fault to their protection settings. A site that drops hundreds of megawatts at once is itself a grid-stability problem, and getting it back can take a manual restart. The model asks what the site should detect, decide and do so that load stays connected, or returns automatically when it cannot.

The model is grounded in two real events. A July 2024 event (1,260 of 1,500 MW) sets the no-automatic-restore figure of 0.84, and an April 2026 event supplies the protection-sensitivity figure.

## What is in the model

The model follows the four Arcadia layers, plus the EPBS (configuration items) view.

| Layer | What it holds |
|---|---|
| **Operational analysis** | 6 entities (Grid Operator, Transmission Owner, Data Center Operator, Regulator, Power Grid, Data Center Facility), 9 operational activities and 3 operational capabilities, including *Keep data center load connected through grid faults* and *Restore lost load quickly and automatically* |
| **System analysis** | One system, *Data Center Grid Ride-Through System*, with 15 system functions (detect a voltage dip, count dips in a window, decide ride through or transfer, bridge the dip, transfer to backup, report to the grid operator, restore load, ramp load back), 3 capabilities and 2 functional chains (FC1 ride-through path, FC2 fault to restored load) |
| **Logical architecture** | 13 logical components, for example Voltage Monitor, Protection Relay (dip-count logic), Battery / UPS Bridge, Flexible-Load Controller, Transfer Switch and Backup Generators, Restoration Controller |
| **Physical architecture** | 12 physical components, including a Power-Quality Meter / PMU, UPS and transfer-switch control firmware, and a Battery Energy Storage System (100 MW / 117.6 MWh) |
| **EPBS** | 3 configuration items: the system, *CI-1 Ride-Through Settings Package* and *CI-2 Battery Energy Storage System* |

**Requirements and needs** are modeled as 12 constraints. Needs N1 to N6 cover no sudden multi-GW loss of demand, automatic load return, consistent protection settings, lowest total cost, clear rules for new and existing sites, and enforceable standards. Requirements R1 to R6 include a lasting-loss probability of at most 0.04 per fault, recovery of 90% of power within 2 seconds, and no manual step to restore.

### The three designs

| Design | Change from the baseline |
|---|---|
| **A** | Baseline: current protection settings, no battery |
| **B** | New protection settings (less sensitive to dips) |
| **C** | New protection settings plus a battery bridge |

Reliability data is attached to the model elements as a *Reliability* property group, with one probability per design for each fault tree branch.

| Fault tree branch | A | B | C |
|---|---|---|---|
| SENS: protection too sensitive | 1.0 | 0.397 | 0.397 |
| C1: battery absent or fails | 1.0 | 1.0 | 0.05 |
| C2: flexible load fails | 1.0 | 1.0 | 1.0 |
| NR: no automatic restore | 0.84 | 0.84 | 0.84 |

Each value is labeled in the model as defined, derived from a real event, or assumed. The battery figure is assumed and could be replaced with vendor datasheet values.

### Diagrams in the model

`[OAB] July 2024 Event` · `[OES] July 2024 Fault Sequence` · `[OCB] Operational Capabilities` · `[SAB] System Architecture` · `[SDFB] System Functions and Chains` · `[LAB] Logical Architecture` · `[PAB] Data Center Ride-Through Physical Architecture (Design C)` · `[CIBD] EPBS: What Gets Bought or Built`

## Open it

1. Install Capella 7.x (the model uses viewpoint version 7.1.0).
2. Clone this repo.
3. In Capella, choose **File, Import, Existing Projects into Workspace**, then select the `model/` folder.
4. Open `DataCenter_GridRideThrough.aird` and browse the diagrams in the Project Explorer.

## Repository layout

```
model/
  DataCenter_GridRideThrough.capella   model content (elements and properties)
  DataCenter_GridRideThrough.aird      diagrams
  DataCenter_GridRideThrough.afm       viewpoint metadata
  .project                             Eclipse project file
```

The fault tree analysis, MATLAB/Simulink work and optimization (goal programming, TOPSIS) from the full project are not in this repository. This repo holds the architecture model only.
