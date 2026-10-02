In order to visualize a configuration and the mission you can use this command:

```bash
cd examples/cu_bridge_test
just graph-view
```

It produces `graph.svg` in the current directory, containing a graph like this with all the missions:
<img width="949" height="1777" alt="image" src="https://github.com/user-attachments/assets/f7781f70-fde3-42a6-a1dc-fd9bfff390b1" />

You can also list the missions from the config or only render a specific mission check `--help` for details:
```
cargo run -p cu29-graph-view -- --help
cargo run -p cu29-schedule-view -- --help
```

Both viewers accept config and output paths. Use `just graph-view-log` or `just schedule-view-log` to add observed timing from an application log.
