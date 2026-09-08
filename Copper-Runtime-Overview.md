# Copper Runtime Overview

Copper is a deterministic, data-oriented runtime for robotics. You describe your system declaratively, Copper compiles the schedule, and every run is bit-for-bit reproducible.

## Task Graph

The task graph defines your system topology, inter-task communication, and message types. It is expressed in RON and drives how Copper builds the runtime.

See [Copper RON Configuration Reference](Copper-RON-Configuration-Reference) for the full schema.

## Runtime Generator

Copper creates an execution plan from the task graph metadata. It preallocates a "Copper List" so execution stays cache-friendly and deterministic.

Two visualizers answer different questions:

- `just dag` shows topology: components, ports, connections, and resources.
- `just plan` shows the exact generated per-CopperList process order with one scheduler model in both projections. Serial is the main CopperList executor with one worker, including woven anytime refinements; parallel is the staggered generated-stage wavefront. Background nodes appear as poll/dispatch gateways in either projection, with arrows into aligned named-pool worker lanes whose open-ended bars expose work that may persist across later CopperLists. Large in-flight depths show a six-CopperList window (`CL n` through `CL n+5`) while reporting the real configured depth. Repeated configured resource targets are highlighted as potential contention, including background jobs and skew outside the nominal wavefront. The columns are ordinal positions, not measured time.

When a config contains missions, `just plan` stacks every mission by default; use `just plan mission=<id>` to select one. `just plan-log` auto-selects the local example log, typed logreader, required features, and mission recorded by normal `cargo run`; use `just plan log=<path>.copper bin=<typed-logreader>` to select inputs explicitly. Observed task segments are packed back-to-back while remaining proportional to recorded process duration, with carried-forward stale slots excluded. Observed overlap on the same declared resource is a risk signal, not proof of lock contention; serialization, queue wait, wrapper overhead, and CPU/worker identity cannot be isolated from the current log. Multi-Copper plans remain unsupported.

## Zero-Copy Data Logging

Messages between tasks are recorded without copying data. Logs can be replayed exactly, making debugging and certification practical.

CopperLists serialize their `id` and `msgs`; their lifecycle `state` remains
runtime-only. Binary logs, Serde exports, Python exports, and remote-debug
snapshots all omit it. Decoding reconstructs `BeingSerialized` internally rather
than restoring recorded lifecycle history.

Unified-log encapsulation version **1** describes only file and section layout;
it must never change for encoded-content changes. Always use the logreader built
for the exact application version that produced the recording. Logstream carries
no version fields in packets, records, RLC fragments, or session manifests.
Compressed metadata keeps the same bytes while reusing `cu-bincode` 2.1's selective
`Uleb128<T>` wrapper for timestamp deltas and metadata backreferences. Ordinary
bincode integers and payload encoding keep their existing representation.

Logstream session manifests carry identity, receiver requirements, and application
schema using standard bincode encoding. Requirements contain only symbol size,
RLC field, window symbols, maximum complete CopperList record bytes, and optional
feedback requirements: report interval and destination key. Feedback timeout and
adaptation bounds stay in the local sender configuration. The receiver validates those values and enforces its own decoder and buffering limits.
RaptorQ geometry comes from packet OTI and uses receiver-local object limits.
Destination ID, MTU, pacing, sender memory budget, repair policy, recovery interval,
and sender object bounds remain local to the sender. For the `ground` test profile
(1128-byte symbols, GF(256), window 64, 65536-byte records), one-way requirements take 11
bincode bytes versus 40 for the former sender plan: 29 bytes saved per repeated
manifest. Savings vary with policy values and destination-name length. Schema and
reconstruction ABI checks remain intact; recovery points still bind the exact
manifest record by digest. Use matching sender and receiver builds.

Logstream packet headers omit packet sequence counters: FEC symbol identifiers
and record identities provide recovery and deduplication. RLC source headers use
32 bytes and repair headers use 36 bytes; RaptorQ headers use 51 bytes. RLC carries
object identity, record length, and fragment index inside its protected source
fragments, and transmits only the active FEC ID bytes. The protected fragment header
uses 20 bytes: magic (4), object ID (8), record length (4), and fragment index (4).
Fragment count and payload length are derived from that geometry and the configured
symbol capacity; fragment kind is implicitly CopperList. The reassembled record
must still match that kind and identity and pass digest verification. This frees
7 bytes per source fragment compared with the previous 27-byte header, allowing
more record data in each fixed-size symbol and sometimes fewer fragments.
RaptorQ transmits 11 OTI bytes, omitting the reserved zero byte at index 5
of the library's 12-byte representation. The receiver restores that byte
before validating geometry and decoding; encoding rejects a nonzero reserved
byte. This saves one byte per RaptorQ source or repair packet.
Preallocated symbol capacity stays at 1128 bytes. At a 1200-byte MTU, packets are
at most 1160 bytes for RLC sources, 1164 for RLC repairs, and 1179 for RaptorQ.
Packet payload length is derived from the complete packet extent supplied by the
carrier, saving two bytes per packet. Serial and transparent-radio adapters frame
byte streams into complete packets before decoding.
Semantic records use a 45-byte header: magic (4), kind (1), object ID (8), and
BLAKE3 digest (32). Payload length is derived from the complete reassembled record,
saving eight bytes per record. The digest still binds kind, object ID, payload length
as a big endian u64, and payload, so recovery-point digest references are unchanged.
Truncated payloads and appended bytes fail digest verification; receiver allocation
bounds still apply to the complete framed record before assembly.
Data packets and feedback reports use the same transport integrity contract,
saving four bytes per packet in both directions. Neither LogStream format carries
an inner CRC. Delivery, ordering, and uniqueness are not guaranteed; feedback
controllers reject stale and duplicate reports using their sequence and counters.
UDP supplies packet integrity through the network stack. Raw serial supplies
neither packet boundaries nor integrity. The framing adapter between LogStream
and raw serial appends a four-byte big endian CRC32C over the complete unescaped
packet, then escapes packet and checksum between delimiters. The adapter verifies and
strips the checksum before delivery, discards damaged frames, and resynchronizes
at the next delimiter. This turns corruption into packet loss before FEC.
The serial adapter's unchanged 514-byte buffer permits packets up to 252 bytes
under worst-case escaping: `(N - 2) / 2 - 4`. Account for framing/checksum bytes,
escaping, and serial start/stop bits when budgeting link throughput. Both serial
peers need the new framing; the older adapter that relied on the common CRC is
incompatible. Direct decoder callers must supply complete, carrier-verified packets.
Record digests and recovery-point digest references retain their content binding.
Sender and receiver must use the matching wire layout.

## Fast Structured Logging

Structured log strings are interned and indexed at compile time. Runtime logging avoids string construction overhead and keeps hot paths fast.

## SDK Capabilities

- Task interface and lifecycle traits for implementing new algorithms, sensors, and actuators.
- Compile-time runtime generation with deterministic scheduling.
- Log readers that export Copper logs using Rust Serde formats.
- Structured log reader for efficient debug and telemetry data.
- Experimental Python support for offline log analysis and single-task prototyping. See [Python Support](Python-Support).
- A growing set of components and drivers (see the [Copper Component Catalog](https://cdn.copper-robotics.com/catalog/index.html)).
- Deterministic log replay and resimulation.
- A minimal simulation environment for hardware-free testing.

## Received native log archives

The feature-gated logstream receiver discovers a sender's manifest through any
`CuStreamRx` resource. `SessionRouter` buffers a bounded number of packets before
manifest discovery and accepts keyframes and anchors in any arrival order. A
restart boundary is usable only after its manifest and keyframe digests and
CopperList ids agree. Missing startup history is recorded as a `LateJoin` gap;
outages and expired recovery windows also produce explicit inclusive gaps.

`cu29_logstream::NativeArchive<P>` derives the expected schema from the generated
application dataset type, validates each received CopperList, and appends its
canonical bytes to the ordinary native `CopperList` section. Only verified
keyframes enter `FrozenTasks`. A `StreamContinuity` section records the manifest,
gaps, verified anchors, and receiver finalization. Use a separate archive path for
each sender/session. This slice requires the matching full-capture native codec.

Ordinary application logreaders can read the archive. `fsck` reports source gaps
and verified anchors, and `cu29_export::stream_continuity_reader` exposes those
records programmatically. Generated recorded replay and indexed state replay
reject missing CopperList history unless a keyframe restores state at the next
boundary. A restart does not fill the missing history or prove completeness of
an unobserved tail.

Generated exact-output replay aligns the next allocated CopperList id with the
recorded recovery boundary and drains pending output between offline iterations.
This preserves IDs after a gap and prevents the replay harness from overrunning
the bounded output pool. Production real-time execution keeps its nonblocking
handoff. Replay harnesses explicitly restore task state from verified keyframes.

Receiver allocation and file I/O stay off the real-time path. The startup packet
cache and completed recovery-object cache have explicit receiver-local bounds in
addition to RLC and RaptorQ bounds. Run `just logstream-receiver-check` in the source
checkout. The [two-process UDP demo](https://github.com/copper-project/copper-rs/tree/master/examples/cu_logstream_demo)
compares the received archive with the onboard log and exercises ordinary
logreader/replay workflows. Run `just` in `examples/cu_logstream_demo` for a clean
link, or select `loss`, `outage`, `late`, `restart`, or `idle` with `just run`. Logs stay under the
example's own `logs/` directory. `just logstream-demo-check` from the root runs all
scenarios, including a real receiver process restart while the sender continues.
The display shows archived records, verified anchors, and explicit gaps.

Generated streaming destinations now have one background sender owning the
carrier, FEC state, bounded queues, and a shared bitrate/burst budget. Byte-deficit
scheduling gives replay and recovery weights 3:1. Ordinary packets expire after
the configured latency from encoded-record admission. All work remains after the
existing real-time ownership handoff; no runtime object waits for transmission.

The manifest and latest complete keyframe/anchor/CopperList-boundary bundle repeat
on a 250 ms local deadline, with overlapping requests coalesced. A transfer finishes
before a newer bundle replaces it. `just run idle` loses the initial transmission,
then recovers one captured CopperList with no subsequent task captures.

Pacing uses `RobotClock` and requires no ground/robot time synchronization.
Generated real-link senders use a running clock when application time is mocked.
Shutdown stops repetition and drains only to the configured latency deadline.
Sender counters and failures are recorded through Copper structured logging.
The destination budget covers explicit sender buffers and continuous state;
thread stacks, channel/allocator bookkeeping, and object-size-bounded RaptorQ
scratch allocations remain additional. Four pending CL boundaries and two pending
keyframes bound cross-worker skew; pressure replaces the oldest pending entries.

`CuFeedbackTx`/`CuFeedbackRx` are logical packet interfaces: a shared duplex carrier
or separate endpoints can supply them. Autonomous operation uses `OneWay<T>`;
future validated feedback will request work through the same scheduler and
retention limits. Feedback protocol/negotiation, adaptation, hybrid reconstruction,
and numeric mission dispatch remain follow-up work. Run `just logstream-pacing-check` for
scheduler, lifecycle, and all six UDP scenario checks.


## Native ground-station telemetry

The UDP demo now includes an optional Ratatui screen. In `examples/cu_logstream_demo`,
start `just dashboard`, then `just sender` in another terminal. Use fresh log paths
for repeated runs. The manual sender runs for about a minute. Space pauses the view;
q closes the receiver and its archive. The screen shows counter/sum values, a counter
chart, packet freshness, archive progress, recovery anchors, and separate source-gap
and UI-overwrite counts.

The std-only `cu29_logstream::telemetry::telemetry_channel` moves successfully archived,
already decoded frames into a bounded circular buffer. User code waits on `ready().await`,
`wait_timeout`, or a registered scheduling waker, then pulls `try_read()` on its own thread.
It receives a stable borrowed typed frame and an exact count of unread overwritten samples,
resuming at the oldest retained frame. Status is coalesced separately and remains readable
while the view is paused. There are no receiver-thread data callbacks. The user owns chart
history, projections, storage, and widgets. The demo uses generated named task accessors.

Storage is preallocated for the ring and one in-flight reader frame; payload-owned allocations
are additional. Recording never waits for slow or disconnected readers.
Both share a process failure boundary. Only successfully archived captures enter this initial
telemetry path; a writer error is reported rather than retried or hidden.

Run `just logstream-telemetry-check` at the repository root for notification/overrun tests,
archive equality with fast/stalled/disconnected readers, terminal layouts, and all six
existing UDP recovery/replay scenarios. The UI dependency is behind the example's `tui`
feature; telemetry is std-only and adds no work to the robot's real-time task path.

This step displays captured outputs. Live deterministic reconstruction is next: extend the
demo with a third task derived from `sum`, omit its output from all transmitted views, and
execute that task through generated Copper replay on the ground before presenting it.
Captured archives can reconstruct omitted outputs later through offline resim. Generated
numeric mission dispatch remains a subsequent milestone.
