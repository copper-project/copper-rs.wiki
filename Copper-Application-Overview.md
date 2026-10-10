# Copper Application Overview

This page shows a minimal Copper application: a task graph definition in RON and the Rust code that implements a simple task and runtime.

## Task graph (RON)

```ron
(
    tasks: [
        (
            id: "src",
            type: "FlippingSource",
        ),
        (
            id: "gpio",
            type: "cu_rp_gpio::RPGpio",
            config: {
                "pin": 4,
            },
        ),
    ],
    cnx: [
        (src: "src", dst: "gpio", msg: "cu_rp_gpio::RPGpioMsg"),
    ],
)
```

## Runtime and task implementation (Rust)

```rust
use std::path::PathBuf;

use cu29::prelude::*;

#[copper_runtime(config = "copperconfig.ron")]
struct MyApplication {}

pub struct FlippingSource {
    state: bool,
}

impl CuSrcTask for FlippingSource {
    type Output<'m> = output_msg!(RPGpioPayload);

    fn new(config: Option<&copper::config::ComponentConfig>) -> CuResult<Self>
    where
        Self: Sized,
    {
        Ok(Self { state: true })
    }

    fn process(&mut self, clock: &RobotClock, output: &mut Self::Output<'_>) -> CuResult<()> {
        self.state = !self.state;
        output.set_payload(RPGpioPayload {
            on: self.state,
            creation: Some(clock.now()).into(),
            actuation: Some(clock.now()).into(),
        });
        Ok(())
    }
}

fn main() {
    let logger_path = "/tmp/mylogfile.copper";

    debug!("Creating application... ");
    let mut application = MyApplication::builder()
        .with_log_path(logger_path, Some(10 * 1024 * 1024))
        .expect("Failed to setup logger.")
        .build()
        .expect("Failed to create runtime.");
    debug!("Running... starting clock: {}.", application.clock().now());
    application.run().expect("Failed to run application.");
    debug!("End of program: {}.", application.clock().now());
}
```

## Clock ownership and raw time

Each `RobotClock` owns its hardware-counter calibration. `clock.now()` reads
the execution timeline as `CuTime`; `clock.raw_now()` reads undisciplined local
counter time as `CuInstant`. Both use nanoseconds, and intervals use `CuDuration`.
Raw instants and execution timestamps are distinct types, so an execution
timestamp cannot be passed as a raw deadline or a raw instant as a message
timestamp. Raw reads are available with or without `clock-sync` and remain
unaffected by synchronization corrections. Clones share the same raw origin and
calibration; compare raw readings within one clock and its clones.

Use ordinary `ctx.now()` for message timestamps. Use `clock.raw_now()` for
reference capture and elapsed-time measurements. Busy waits take an explicit
clock handle: `clock.busy_wait_for(duration)` measures a raw duration and
`clock.busy_wait_until(raw_deadline)` accepts a raw deadline from that clock or a
clone. A mock clock's control handle must advance time during a wait.

`CuInstant` readings come from the clock handle. Reconstruct captured raw
readings with `CuInstant::from_nanos(nanos)` using that clock's origin. A recorded
`ClockSnapshot::at(instant)` maps a raw instant to execution `CuTime`. The mock
control handle offers `raw_now()` for typed raw readings; its existing `now()`
accessor retains the legacy counter view as `CuTime`.

For a deeper explanation of task lifecycle hooks and scheduling, see [Task Lifecycle](Task-Lifecycle).
