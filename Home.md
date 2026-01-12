# Copper Wiki

<img src="imgs/cu29.png" width="80" align="right" alt="Copper logo" />

Copper is a deterministic robotics runtime written in Rust. Think of it as a "game engine for robots": describe your system declaratively, compile the schedule, and run deterministically from cloud simulation down to embedded controllers.

**Why Copper**
- ⚡ Sub-microsecond latency with a zero-alloc, data-oriented runtime.
- ⏱️ Deterministic replay for debugging and certification.
- 🧠 Interoperable with ROS 2 via bridges.
- 🪶 Runs anywhere from x86 servers to bare metal.

> Ready to get started? Check out the [README](https://github.com/copper-project/copper-rs#readme) or jump into [Build and Deploy a Copper Application](Build-and-Deploy-a-Copper-Application).

---
## What's New

- 📝 [Copper Release Notes](Copper-Release-Notes)

## Start Here

| Topic | What you'll get |
| --- | --- |
| 🚀 [Build and Deploy a Copper Application](Build-and-Deploy-a-Copper-Application) | Project structure, build artifacts, and deployment flow. |
| ⚙️ [Copper Configuration file Reference](Copper-RON-Configuration-Reference) | The RON schema for tasks, messages, and connections. |
| 🗺️ [Copper Configuration and Mission Visualization](Config-and-Missions-Visualization) | Render task graphs and mission definitions. |
| 🧭 [Copper Tasks lifecycle overview](Task-Lifecycle) | How tasks run, pause, and serialize state. |
| 🧩 [Modular Configuration](Modular-Configuration) | Split big configs into reusable chunks. |
| 🌉 [Copper Bridge concept](CuBridge-Concept) | Link Copper to external systems and protocols. |
| 🧰 [Resources](Resources) | Wire hardware and shared services into tasks and bridges. |
| 🔧 [Baremetal Development](Baremetal-Development) | Running Copper as a bare-metal runtime. |
| 🖥️ [Supported Platforms](Supported-Platforms) | Desktop, mobile, and embedded targets. |

## Visual Overview

| Task Lifecycle | Build and Deploy | Missions |
| :--: | :--: | :--: |
| [![Task lifecycle](imgs/lifecycle.svg)](Task-Lifecycle) | [![Deployment](imgs/deployment.svg)](Build-and-Deploy-a-Copper-Application) | [![Missions](imgs/missions.svg)](Config-and-Missions-Visualization) |

## Resources

- 🧱 [List of available components](Available-Components)
- 📚 [API Documentation on docs.rs](https://docs.rs/cu29)
- 🧪 [Bleeding edge API Documentation (master branch)](https://copper-project.github.io/copper-rs/)
- 📦 [Main crate on crates.io](https://crates.io/crates/cu29)
- 💻 [Source code on GitHub](https://github.com/copper-project/copper-rs)
- 🛠️ [Contributing guide](https://github.com/copper-project/copper-rs/blob/master/CONTRIBUTING.md)

---
