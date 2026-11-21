# SwarmForge (`crvscience-swarmforge` v1.3.0)

> SwarmForge: 3D Isometric Automated Robotic Factory & Swarm Intelligence Simulation Game

## Quick Links & Mirrors
- **CRV Science Portal**: https://crvscience.com/apps
- **GitHub**: https://github.com/bpwhite/crvscience-swarmforge
- **Codeberg Mirror**: https://codeberg.org/crvscience/crvscience-swarmforge
- **GitLab Mirror**: https://gitlab.com/bpcwhite/crvscience-swarmforge
- **SourceForge Mirror**: https://sourceforge.net/p/crv-science-apps/code/ci/crvscience-swarmforge/tree/
- **SourceForge Releases (Files)**: https://sourceforge.net/projects/crv-science-apps/files/

## Clone Commands
```bash
# GitHub
git clone https://github.com/bpwhite/crvscience-swarmforge.git

# Codeberg
git clone https://codeberg.org/crvscience/crvscience-swarmforge.git

# GitLab
git clone https://gitlab.com/bpcwhite/crvscience-swarmforge.git

# SourceForge
git clone https://git.code.sf.net/p/crv-science-apps/code -b crvscience-swarmforge
```

## Documentation Overview

# SwarmForge (`swarmforge` v1.3.0)

![SwarmForge 3D Isometric Robotic Factory & Swarm Robots View](validation/headless_screenshot.png)

Native safe-Rust (`#![forbid(unsafe_code)]`) 3D isometric automated robotic factory simulation game featuring **bespoke articulated 3D CAD models**, **industrial disasters & fire suppression turrets**, **routine robot maintenance (`RepairBot` + `BotRepairStation`)**, **overhead cheering `MotivationDrone`s**, **periodic outbound cargo drone sorties**, **progressive 6-tier non-obstructing warehouse flare**, **indoor ambient micro-drones**, and **tri-grid (`0.8u`) A* collision-free navigation**.

## What's New in v1.3.0
- **Disaster & Fire Suppression Engine (`src/disasters.rs`)**: Thermal Station Fires, HV Arc-Flash Overloads, Cryo Coolant Ruptures, and Firmware Logic Glitches with automatic `FireSuppressionTower` cryo-foam streams (`R = 10.5u`), `RepairBot` emergency response, and HUD manual suppression/test-drill controls.
- **Routine Robot Maintenance (`RepairBot` + `BotRepairStation`)**: Working bots gradually accumulate mechanical wear (`integrity`); bots autonomously pit-stop at `BotRepairStation` diagnostic bays (`+100%` tune-up + temporary overclock boost) or receive mobile in-field repairs from `RepairBot`s.
- **Periodic `DeliveryDock` Cargo Drone Fly-Offs**: Outbound quad-rotor cargo drones latch product pods underneath, climb vertically, bank across the sky beyond the factory perimeter, and return for precision helipad landings.
- **`CheerBot` Motivation Drone (`MotivationDrone`)**: Non-obstructing coaxial aerial unit cruising overhead (`y = 2.6u`), broadcasting periodic cheer bursts (`+22%` servo cadence & movement morale aura).
- **Continually Evolving Warehouse Flare & Indoor Micro-Drones**: 6 progressive non-obstructing perimeter & rafter architectural tiers (safety bollards, sodium/LED floodlight towers, digital production scoreboards, overhead cyan busbar trusses, spinning holo-pylons, golden monument) plus cruising indoor LiDAR & micro-courier drones.

## Quick Start

```bash
cargo test
cargo run --release
cargo run --release -- --headless-ticks 600 --export-json swarmforge_save.json
```

## Citation (`CITATION.cff`)
```yaml
cff-version: 1.2.0
message: "If you use this software or its validation datasets, please cite both the software repository and the accompanying CRV Science Apps monograph."
type: software
title: "SwarmForge: 3D Isometric Automated Robotic Factory and Swarm Intelligence Simulation Game"
version: "1.3.0"
date-released: "2026-11-15"
doi: "10.5281/zenodo.24244093"
url: "https://crvscience.com/apps"
repository-code: "https://github.com/bpwhite/crvscience-swarmforge"
license: "GPL-3.0-or-later"
authors:
  - family-names: "White"
    given-names: "Bryan P."
    affiliation: "CRV Science Labs"
    orcid: "https://orcid.org/0000-0003-4191-3511"
keywords:
  - "swarm robotics"
  - "multi-agent systems"
  - "isometric factory"
  - "simulation game"
  - "Rust"
preferred-citation:
  type: article
  title: "SwarmForge: 3D Isometric Automated Factory and Swarm Robotics Simulation Game"
  authors:
    - family-names: "White"
      given-names: "Bryan P."
      affiliation: "CRV Science Labs"
      orcid: "https://orcid.org/0000-0003-4191-3511"
  year: 2026
  journal: "CRV Science Apps Preprints"
  doi: "10.5281/zenodo.24244093"
  url: "https://crvscience.com/apps/preprints/swarmforge-isometric-swarm-factory-game"
  notes: "Preprint ID: APP-PREPRINT-18"
references:
  - type: article
    title: "The CRV Science App Network: Twenty Open-Source Rust Programs for Science, Data, and Simulation"
    authors:
      - family-names: "White"
        given-names: "Bryan P."
        affiliation: "CRV Science Labs"
        orcid: "https://orcid.org/0000-0003-4191-3511"
    year: 2026
    journal: "CRV Science Apps Preprints"
    doi: "10.5281/zenodo.24222398"
    url: "https://crvscience.com/apps/preprints/crv-science-public-apps-network"
    notes: "Preprint ID: APP-PREPRINT-01 (CRV Science Open-Source Apps Network Overview)"
```
