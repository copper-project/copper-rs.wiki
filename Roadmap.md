# Roadmap

This page tracks recently delivered features and items we plan to build next.

## Shipped

- [x] Buffer pools for zero-copy large inter-task transfers.
- [x] Missions to switch between multiple DAGs in a single configuration file.
- [x] Modular configuration with includes and parameterization.
- [x] ROS2/DDS interfacing with source and sink bridges.
- [x] Microcontroller support via `no_std` for bare-metal targets.
- [x] MCAP export for Foxglove and ROS logging interoperability, with schemas
  derived automatically from generated output metadata.

## Planned

- [ ] Log compression and selection to reduce log size and filter data.
- [x] Parallel CopperLists with explicit Pipeline execution planning.
- [x] Execution planners and profile-guided schedule optimization.
- [ ] Swarm support using Zenoh (sink done, needs source).
