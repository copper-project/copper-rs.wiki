# Copper Documentation

<img src="imgs/cu29.png" width="80" align="right" alt="Copper logo" />

Copper is a deterministic robotics runtime and SDK written in Rust. Define your robot's task graph in configuration, then build, run, record, and replay it on targets from Linux to bare metal.

**[Read the Copper book](https://copper-project.github.io/copper-rs-book/)** for tutorials and a guided tour, from your first project through Copper's core concepts. Use this wiki to look up configuration, runtime behavior, and development tools.

**[Release notes](Copper-Release-Notes)** cover changes between versions and migration guidance.

## Set Up an Application

| Topic | What it covers |
| --- | --- |
| [Application overview](Copper-Application-Overview) | Project structure and a minimal task graph. |
| [Project templates](Project-Templates) | Scaffold a new Copper project. |
| [Build and deploy](Build-and-Deploy-a-Copper-Application) | Build artifacts and deployment. |
| [Supported platforms](Supported-Platforms) | Desktop, SBC, and embedded targets. |
| [Bare-metal development](Baremetal-Development) | Run Copper on microcontrollers. |

## Runtime and Configuration

| Topic | What it covers |
| --- | --- |
| [Runtime overview](Copper-Runtime-Overview) | Execution model and SDK capabilities. |
| [Task lifecycle](Task-Lifecycle) | Task execution, lifecycle hooks, and state. |
| [Bridges](CuBridge-Concept) | Connect Copper to external systems and protocols. |
| [Resources](Resources) | Wire hardware and shared services into tasks and bridges. |
| [SDK features](SDK-Features) | Crate features and how to enable them. |

| Configuration | What it covers |
| --- | --- |
| [RON reference](Copper-RON-Configuration-Reference) | Configuration fields for tasks, messages, and connections. |
| [Modular configuration](Modular-Configuration) | Split configurations into reusable files. |
| [Graph and mission visualization](Config-and-Missions-Visualization) | Render task graphs and mission definitions. |

## Development and Debugging

| Topic | What it covers |
| --- | --- |
| [Task automation with just](Task-Automation-with-Just) | Build and development helpers. |
| [Reading unified logs](Reading-Unified-Logs) | Inspect recorded messages and runtime logs. |
| [Self-describing logs](Self-Describing-Logs) | Startup catalogs, metadata rollover, and offline decoding. |
| [Remote debugging](Remote-Debugging) | Inspect recorded runs through the debug API. |
| [Python support](Python-Support) | Work with Copper from Python. |
| [Benchmarks](Benchmarks) | Performance measurements and comparisons. |

## Visual Guides

| Task Lifecycle | Build and Deploy | Missions |
| :--: | :--: | :--: |
| [![Task lifecycle](imgs/lifecycle.svg)](Task-Lifecycle) | [![Deployment](imgs/deployment.svg)](Build-and-Deploy-a-Copper-Application) | [![Missions](imgs/missions.svg)](Config-and-Missions-Visualization) |

## Reference and Project Links

| Resource | What it provides |
| --- | --- |
| [Component catalog](https://cdn.copper-robotics.com/catalog/index.html) | Browse available components. |
| [API documentation](https://docs.rs/cu29) | Published Rust API reference. |
| [Development API documentation](https://copper-project.github.io/copper-rs/) | Documentation built from the master branch. |
| [cu29 on crates.io](https://crates.io/crates/cu29) | Published crate versions. |
| [FAQ](FAQ) | Answers to common questions. |

| Project | Where to go |
| --- | --- |
| [Source code](https://github.com/copper-project/copper-rs) | The Copper repository. |
| [Contributing guide](https://github.com/copper-project/copper-rs/blob/master/CONTRIBUTING.md) | How to contribute changes. |
| [Contribution ideas](Ideas) | Larger projects to collaborate on. |
