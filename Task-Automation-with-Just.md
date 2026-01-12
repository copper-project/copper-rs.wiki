# Task Automation with just

Copper uses [`just`](https://github.com/casey/just) to keep common tasks repeatable. `just` looks for the nearest `justfile`, so run it from the project directory you want to work in.

## Install

Follow the installation instructions in the [`just` README](https://github.com/casey/just#installation) for your platform.

## Discover commands

```bash
just -l
```

## Where to run `just`

- Repo root: CI and lint helpers.
- Examples:
  - `examples/cu_caterpillar`
  - `examples/ros_caterpillar`
  - `examples/ros_zenoh_caterpillar`
  - `examples/cu_rp_balancebot`
  - `examples/cu_elrs_bdshot_demo`
  - `examples/cu_standalone_structlog`
- Components:
  - `components/sources/cu_ads7883`
  - `components/sinks/cu_rp_sn754410`
  - `components/payloads/cu_ros_payloads`
- Support utilities:
  - `support` (general deploy/sdcard)
  - `support/docker` (build/run dev containers)
