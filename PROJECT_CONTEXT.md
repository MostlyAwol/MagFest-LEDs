# MagFest-LEDs: project context for architectural discussions

Prepared December 2, 2026 from repository revision `2706227` and the conversation available in this session. Controller version: `3.2026.10.21`.

This document is intended to be given to another AI without the codebase. It describes what exists, what still needs validation, and what could be explored. It contains no credentials or device-specific configuration values.

## Evidence and status conventions

- **Implemented:** present in this checkout. This does not imply deployment or successful physical testing.
- **Documented next step:** recommended or required by the repository's operations guides; not a committed delivery schedule.
- **Speculative:** a discussion possibility inferred from current limitations, with no evidence of an approved plan.
- **Historical:** retained code or documentation that does not define the current operating approach.

Earlier conversations were not available in this session. Consequently, this document cannot reconstruct unrecorded ideas, promises, or the owner's reasoning. Historical context below comes from source, Git history, and repository guides. Explanations inferred from implementation are identified as such.

The most reliable sources are `magfest_led.py`, the recovered files under `Pi/`, `RELIABILITY.md`, and `PI_SETUP_GUIDE.md`. The README links to the newer guides but much of its body still describes version `2.2026.01.08d`, including bugs and missing services that have since been addressed. Old source header dates and some inline comments are also stale.

## Purpose and objectives

MagFest-LEDs controls a planned/operational fleet described in the setup guide as 30 headless light sticks for a MAGFest LAN party room. Each stick has a Raspberry Pi Zero connected to a network switch and 300 addressable RGB LEDs. Its main purpose is to turn switch traffic into a visible, changing bandwidth bar. Remote commands also select decorative animations and solid colors.

The current engineering focus is reliable unattended operation: keep controls usable during network failures, show understandable fault states, detect frozen or failed workers, recover through systemd, preserve a usable local program when updates fail, and make fleet troubleshooting possible from a laptop. A repeatable, qualified OS/software/hardware image is an operational objective.

This is a relative activity display, not a traffic accounting system. The monitored counter belongs to one configured switch interface; it is not the Pi's own traffic, a sum across the switch, or automatically a percentage of negotiated link speed.

## Architecture and runtime design — implemented

Each stick operates independently. There is no central server, persistent database, web dashboard, or fleet orchestration service in the current implementation.

```text
Switch LLDP advertisement -> lldpd/lldpctl -> switch management IPv4 address
Switch SNMP counter ------> bandwidth worker -> smoothing/scaling -> LED strip

Laptop/controller -- ASCII UDP commands --> receiver thread
                                           | validated command tuples
                                           v
                                      bounded queue
                                           v
                                 main loop / mode dispatch
                                           |
                                one active LED worker

Main loop -> local JSON status + journal logs + systemd notifications
Laptop <--- JSON STATUS response from receiver thread
systemd -> startup, process watchdog, restart on failure
```

The application is a single Python file with module-level mutable state and functions. Hardware imports occur inside `main()`, allowing tests to import logic without Pi libraries. The runtime has three main execution roles:

1. **Main thread:** initializes hardware/socket/signals, starts in `BANDWIDTH`, performs LLDP discovery, dispatches queued commands, supervises workers, writes status, and sends systemd readiness/watchdog notifications.
2. **UDP receiver daemon thread:** receives and validates datagrams; responds to `STATUS` directly; queues other valid commands. Socket receive timeout is 0.5 seconds.
3. **LED daemon worker:** runs bandwidth monitoring or one looping animation. Mode changes stop and join the old worker before starting a new one. `FILL` and `STOP` are handled synchronously without a continuing LED worker.

The main thread also writes LEDs during initialization, mode transitions, static fill, and cleanup. The intended ownership rule is that a prior LED worker must stop before those transitions proceed. A replacement worker is never started over a stuck old one.

### Hardware and dependencies

- Pi Zero family; exact models and Ethernet adapter details remain to be recorded.
- 300 NeoPixel-compatible pixels, GRB order, GPIO 18 (physical pin 12), brightness `0.2`, buffered writes with `auto_write=False`.
- Effects commonly assume 60 groups/rings of five pixels. Strip length is not generally configurable.
- Linux/Raspberry Pi OS, Python 3, Adafruit Blinka/NeoPixel and the Pi hardware backend, EasySNMP with native Net-SNMP libraries, and `lldpd` providing `lldpctl`.
- The documented fresh-install path targets Raspberry Pi OS Trixie but still needs physical qualification. Dependency versions are not pinned.
- The current service runs as root for the GPIO/PWM backend. The working electrical design, power injection, fusing, and level shifting are not fully documented.

### Configuration surface

| Setting | Implemented behavior |
| --- | --- |
| Switch address | `--switch` or `MAGFEST_SWITCH`; otherwise LLDP discovery |
| Discovery interface | `--interface`, default `eth0` |
| Counter OID | `--oid` or `MAGFEST_OID`; default `1.3.6.1.2.1.2.2.1.10.49` |
| SNMP access configuration | SNMP v2c; community supplied through `MAGFEST_SNMP_COMMUNITY`; value deliberately omitted here |
| UDP listener | All local IPv4 interfaces, default port `42424`; `--port` overrides port |
| Status file | `--status-file`, default `/run/magfest-led/status.json` |
| Power commands | Disabled unless launched with `--allow-power-commands` |
| Legacy clear flag | `-c` / `--clear` accepted for compatibility; normal cleanup already clears LEDs |
| Launcher overrides | `MAGFEST_PYTHON`, `MAGFEST_WORKDIR`, `MAGFEST_DOWNLOAD_URL` |

## Major components and responsibilities

| File/component | Responsibility and status |
| --- | --- |
| `magfest_led.py` | Implemented controller: parsing, UDP, discovery, SNMP sampling, animations, supervision, status, signals, systemd notifications |
| `Pi/runled.sh` | Current recovered launcher, hardened in this checkout; optional update download, validation, backup, atomic replacement, foreground Python execution |
| `Pi/runled.service` | Relevant recovered systemd unit with revised notify/watchdog settings; default launch path `/home/magfest/runled.sh` |
| `Pi/set-hostname-from-mac.sh` and `.service` | Existing first-boot hostname setup; names devices `led-aa-bb-cc` using the last three MAC octets |
| `tools/stick_status.py` | Standard-library laptop CLI querying supplied hosts concurrently, up to eight workers; one JSON result per target and a nonzero exit for selected fault states |
| `tools/pi_diagnostics.py` | Read-only Pi diagnostics: environment/package information, power/temperature/storage, networking, LLDP, service logs, checkout identity, possible startup-file paths |
| `tests/test_controller.py` | Simulated hardware/SNMP tests and local UDP/subprocess controller integration |
| `tests/test_runled.py` | Active launcher tests with fake download tools; offline fallback, replacement, argument forwarding, failure propagation |
| `tests/test_autostart.py` | Tests for historical launcher fallback behavior |
| `PI_SETUP_GUIDE.md` | Consolidated installation, qualification, fleet identity, operations, update and rollback instructions |
| `RELIABILITY.md` | Reliability changes, failure semantics, configuration and troubleshooting rationale |
| Root `magfest-led.service` | Generic alternative sample for `/opt/MagFest-LEDs`, not the recovered deployment's primary unit; do not enable both LED services |
| `Pi/autostart.sh` | Historical launcher using older paths and an HTTP update source; not the active sticks' current approach |
| `README.md`, `How To Setup From Fresh.txt` | Introductory/historical material; older setup instructions are incomplete for current behavior |

License: GPL v3; see `LICENSE`.

## Data structures and processing workflows

### Commands and mode transitions

One ASCII command is sent per UDP datagram. Names are case-insensitive; whitespace and trailing newlines are accepted. Maximum accepted payload is 4,096 bytes. The parser returns a tuple `(mode, color, value)` where color is an RGB integer tuple or `None`; value is a speed/amount integer or `None`.

Commands are queued FIFO in `queue.Queue(maxsize=64)`. Invalid/oversized packets and queue overflow increment health counters. Invalid commands leave the running mode unchanged. Only `STATUS` replies; mode changes have no acknowledgment, delivery guarantee, or confirmation of completion.

| Command | Behavior |
| --- | --- |
| `BANDWIDTH` | Monitor the configured/discovered switch, or show discovery animation |
| `RAINBOW` | Continuous rainbow spread along the strip |
| `FF RRGGBB [delay]` | Alternate colored halves; delay is validated but timing remains fixed at 0.5 seconds |
| `FILL RRGGBB [amount]` | Static fill of 1–60 groups; default 60; preceding mode is cleared first |
| `WIPE RRGGBB [delay]` | Repeated group-wise fill |
| `CHASE RRGGBB [delay]` | Repeating theater-style chase |
| `BEAT RRGGBB [delay]` | Upward fill/downward clear |
| `RBEAT RRGGBB [delay]` | Reverse beat |
| `RBBEAT [delay]` | Beat cycling through a six-color palette |
| `STOP` | Stop effect and clear strip |
| `STATUS` | Return current JSON status without changing mode |
| `REBOOT`, `SHUTDOWN` | Request system power action only when explicitly enabled at launch |

Colors are six hex digits without `#`. Delay arguments are 1–250 milliseconds, default 60. There are extra legacy animation functions in the source, such as `rainbow()` and `theaterChaseRainbow()`, but they are not exposed as command modes or included as supported new features.

Mode changes set a shared stop flag and `threading.Event`; animation waits use the event so they can be interrupted. The old worker has a five-second join deadline. Failure to stop is fatal, allowing the process supervisor to recover instead of risking competing hardware writers.

### Discovery and bandwidth calculation

1. Start the UDP listener and select `BANDWIDTH`. If no explicit switch is set, show alternating amber halves.
2. Execute `lldpctl -f keyvalue` with a three-second subprocess timeout. Look for an IPv4 management address under `lldp.<interface>.chassis.mgmt-ip`. Retry discovery ten seconds after a failed attempt completes.
3. Retain the first discovered address for the process lifetime. Discovery runs only when bandwidth mode needs an address; animation commands can work while the switch is unavailable.
4. Create an EasySNMP v2c session with one-second request timeout and zero native retries. Read the configured incoming-octet counter and pause one second after each iteration; the interval is not an exact fixed-rate clock.
5. Determine counter width from response type (`COUNTER64` versus 32-bit). Compute `bits_per_second = octet_delta * 8 / monotonic_elapsed_seconds`.
6. For a decreasing counter, accept wraparound only if the old value is near the upper 10% boundary and the new one near the lower 10%; otherwise rebaseline. Missing baselines produce no rate sample.
7. Keep up to ten valid rates in `deque(maxlen=10)` and use their arithmetic mean. Clear the baseline and smoothing window after errors so recovery does not turn an outage into a false spike.
8. Select a display scale and map average rate to 60 groups, clamped to at least two and at most 60. Colors also vary in intensity along the bar; short pauses animate height changes.

| Full-bar scale | Color |
| --- | --- |
| 100 Kbit/s | Magenta |
| 1 Mbit/s | Cyan |
| 10 Mbit/s | Blue |
| 100 Mbit/s | Green |
| 1 Gbit/s | Yellow |
| 10 Gbit/s | Red |

The scale increases when average traffic reaches the current full-bar rate and decreases at or below 5% of the current scale. These asymmetric thresholds provide hysteresis. Scale changes and recovery force repainting even when bar height is unchanged. Idle traffic keeps the minimum bar rather than the historical full-stick RGB cycling.

On SNMP failure, the strip clears except for the last 15 pixels in red. The session is recreated and retried; error stack traces are limited to once per minute. Recovery automatically restores bandwidth rendering. A return to `BANDWIDTH` is needed after an operator selects a different animation.

### Health, status, and supervision

`health` is a shared dictionary with `state`, `mode`, `snmp_failures`, `last_snmp_success`, `last_error`, `bits_per_second`, `invalid_commands`, and `dropped_commands`. `status()` adds `hostname`, `version`, `switch_ip`, `oid`, `pid`, `uptime_seconds`, and `timestamp`.

States include `starting`, `discovery`, `monitoring`, `snmp_error`, `animation`, `stopped`, and `exited`. Mode records the requested effect; state records operational condition. `bits_per_second` is the smoothed estimate and can retain an old value outside successful monitoring, so consumers should inspect state and freshness too. Health snapshots are best-effort shared reads, not a locked transaction or versioned API schema.

The receiver answers `STATUS` directly. The main loop atomically replaces the local JSON file every 30 seconds and on successful normal cleanup, and emits a health log every 30 seconds. `/run` is intended to avoid repeated SD-card snapshot writes. A leftover status file must be checked for staleness; a missing UDP reply cannot distinguish a network failure from a dead controller or Pi.

Worker exceptions flow through `worker_errors`, a queue checked by the main loop. A live LED worker with no progress for 15 seconds causes a fatal error. Progress usually means a completed strip write; a successful bandwidth poll/render also counts when a steady bar requires no write.

SIGINT/SIGTERM set the stop state. Normal cleanup stops the worker, clears/deinitializes LEDs, and writes an exited status. Native hardware hangs can prevent this cleanup; it is an attempted orderly path, not a guarantee.

The controller sends `READY=1`, `WATCHDOG=1`, and `STOPPING=1` through the systemd notification socket using the standard library. Readiness means the control loop is initialized, not that the switch is reachable. Main-loop watchdog notification is separate from LED-worker progress supervision.

### Startup, updates, and identity

The recovered service runs as root, requests network-online/LLDP/hostname services, orders LED startup after hostname setup, creates the runtime status directory, and captures output in the journal. Its revised configuration retains a 60-second pre-start sleep, uses a 120-second startup deadline and 30-second watchdog, and restarts failures after five seconds with start rate limiting disabled. Every restart includes the sleep. A deliberate service stop stays stopped.

The default launcher fetches only `magfest_led.py` from the project's GitHub `main` branch on every service start. It downloads beside the installed file, rejects empty or syntactically invalid Python, saves the installed file as `.previous`, and atomically renames the candidate. Download failure falls back to the installed copy. It runs Python unbuffered with foreground `exec`, preserving systemd's process ownership, logging and exit status. It does not update packages, service definitions, or itself.

The setup guide recommends executing the known local controller directly during commissioning through a systemd drop-in. Optional updates should then use a tested, published commit URL. These configurations are documented procedures; they are not proof of settings currently installed on any stick.

The hostname helper prefers `eth0`, then `wlan0`, then another non-loopback interface. Its marker `/var/lib/hostname-from-mac.done` prevents repeat execution. It also writes the marker after some missing/invalid-interface paths, so the marker alone does not prove a successful rename. Cloning a commissioned image can copy that marker and other machine identities; hostname generation alone is not complete clone provisioning.

## Important decisions and rationale

| Decision | Reasoning and tradeoff |
| --- | --- |
| Keep independent controllers and UDP commands, including LAN broadcast use | Preserves existing control behavior with little infrastructure; commands remain unauthenticated and unacknowledged |
| Replace shared command strings with validation and a bounded queue | Avoid lost/stale arguments and protect the receiver from malformed/flooded input; overload can still discard commands |
| Keep remote animations usable during discovery/SNMP outages | A failed traffic source should not make a stick uncontrollable; synchronous discovery can still delay command application by up to its subprocess timeout |
| Treat network faults as retryable and worker failures as fatal | Recover from switch outages locally; let systemd replace a broken process instead of leaving frozen LEDs |
| Stop old workers before changing modes | Avoid simultaneous LED access; a stuck worker escalates to process recovery |
| Use monotonic elapsed time and rebaseline after gaps | Variable request/animation delays should not distort rates or create recovery spikes |
| Use scale hysteresis and a smoothed relative bar | Inferred intent: make activity legible across large rate ranges without rapid scale oscillation; absolute throughput requires interpreting the color |
| Keep idle as a minimum bar and reserve a distinct red fault pattern | Replace ambiguous legacy low-traffic RGB cycling with an interpretable monitoring/fault distinction |
| Use standard-library status/systemd notification support | Add observability and supervision without another controller Python dependency |
| Keep updates atomic with an installed-copy fallback | Offline or interrupted downloads should not destroy startup; syntax checks cannot guarantee a working release |
| Preserve the recovered 60-second startup delay | Its original hardware/startup reason is unknown; newer retries do not prove it is safe to remove |
| Disable remote power commands by default | Reduce accidental network-triggered shutdowns while retaining opt-in compatibility |
| Leave hostname service behavior intact | Preserve recovered working behavior while documenting identity limitations and ordering LED startup after it |

## Current implementation and validation status

**Implemented in the repository:** the controller reliability work above, status and diagnostic CLIs, hardened current and historical launchers, revised service configuration, MAC hostname helper, automated tests, and consolidated operations guide.

**Automated verification in this review:** `python -m unittest discover -s tests -v` passed all 30 tests on the Windows development machine on December 2, 2026. Coverage includes command parsing, animation stop/pixel bounds, rate/wrap logic, SNMP interruption/recovery, worker failure/stall detection, repainting, status-file replacement, malformed UDP survival, actual controller-loop subprocess operation with fake hardware, and launchers with simulated downloads. Windows tests exercise the signal handler directly; OS SIGTERM delivery is asserted by the subprocess test on Linux, not demonstrated by this Windows run.

**Deployment is unverified:** repository notes say the revised reliability files had not been installed on a Pi when those notes were written. This review did not access a Pi or confirm fleet state. Current source and passing simulation tests must not be presented as a deployed, hardware-qualified release.

**Still needs physical validation:** GPIO timing and native driver behavior, real EasySNMP/LLDP output, fresh Trixie dependency installation, systemd readiness/watchdog/stop behavior, network and offline boots, power/storage resilience, and extended soak testing. The original working image remains the recovery baseline described by the guides.

## Known limitations and unresolved problems

- **Measurement:** default OID is 32-bit incoming octets on interface index 49. Multiple wraps between polls and counter resets near wrap boundaries are ambiguous. Counter discontinuity timestamps are not polled. The correct uplink/index and 64-bit counter support must be checked per switch.
- **Discovery:** IPv4 only; first discovered switch address is cached until process restart. No automatic rediscovery after switch replacement/address change, uplink selection, or multi-port aggregation.
- **Control:** no authentication, encryption, command IDs, acknowledgments, scheduling, synchronized fleet effects, or persisted selected mode. Startup returns to bandwidth. Queueing can delay mode changes under load; `STATUS` reports health rather than confirming a command completed.
- **Concurrency:** global mutable state and best-effort health snapshots make extension harder. Main-thread discovery and transitions can briefly delay processing; static fill and hardware calls also run on main-thread paths.
- **Recovery:** Python/systemd cannot guarantee recovery from a frozen Pi, power loss, SD failure, or all native hangs. This is a process watchdog, not a configured hardware watchdog. Cleanup may fail when hardware is stuck.
- **Update safety:** a syntactically valid runtime-broken update is still installed. There is no automatic runtime rollback. `.previous` means last installed, not last hardware-qualified; repeated starts can overwrite it. Default `main` downloads can produce fleet drift or repeated failures.
- **Compatibility:** old controllers without notifications cannot safely be paired with the revised notify/watchdog unit, including as an offline cached fallback.
- **Hardware/configuration:** 300 pixels, five-pixel groups, GPIO and brightness are hardcoded; electrical design and exact working package/OS versions are not recorded completely. No lockfile or automated full installer/provisioner exists.
- **Boot/identity:** why 60 seconds is needed remains unknown. MAC suffix naming is not a complete identity uniqueness guarantee; adapter availability/order and copied markers can produce surprises. Clone machine IDs, SSH host keys, and network identifiers need a repeatable process.
- **Operations:** journal retention depends on the image. No automatic host inventory discovery or central history exists. Running version is a manual string, not a reported source commit/hash. Documentation contains historical inconsistencies.
- **Animation details:** `FF` ignores its validated delay; unused legacy functions should not be assumed to satisfy the same supervision/interruptibility guarantees as exposed modes.

## Documented next steps and improvements — not yet established as complete

The repository does not contain a separate approved feature roadmap. Its concrete next steps are mainly commissioning and reliability work:

1. Preserve the working image and qualify one spare Pi/card before changing the fleet. Test real traffic, outage/recovery, remote commands, clean shutdown, crash and stall recovery, repeated cold boots and a soak run. Repeat the build on a second card/stick.
2. Record exact Pi/adapter models, stable network interface names, OS/kernel/Python/package versions and boot settings, LED/wiring/power design, switch models/network access policy, and intended monitored interfaces.
3. Verify switch support and select the appropriate 64-bit incoming-octet OID. The controller already supports `COUNTER64`; selecting a verified counter is the remaining operational step.
4. Choose a tested release, archive its image/configuration/package record, and freeze it before the event. Prefer a qualified local controller or pin the optional download URL to a published tested commit. Roll out a small batch first and compare running versions via `STATUS`.
5. Establish a repeatable clone/device identity process, physical labels, DHCP/DNS arrangements, and a fleet inventory usable by `stick_status.py`.
6. Investigate the original startup-delay requirement on hardware before considering its removal. Verify bounded log retention on the actual image.
7. Update installation documentation with measured qualification results and reconcile historical README assertions with current behavior.

## Previously recorded ideas and alternatives not implemented as automatic features

These are recoverable from repository guidance, not claims about inaccessible conversations:

- **Automatic release/runtime rollback:** the reliability notes identify a separate release/rollback mechanism as a possible answer to runtime-broken updates. Current implementation has only download fallback and manual restoration of a backup/known release.
- **Automated clone generalization:** explicitly noted as absent. A procedure is recommended, but no tool regenerates machine identity and host keys or resets provisioning state.
- **Counter discontinuity tracking:** explicitly identified as not polled; could improve reset interpretation but is not part of current sampling.
- **Known-good event release and fleet inventory:** documented operational direction, not an implemented central inventory/release service. Local-copy commissioning and commit URL overrides already provide manual building blocks.
- **Removing/reducing the boot delay:** deferred pending investigation, rather than an agreed optimization to apply immediately.

## Speculative architectural discussion ideas — no approved plan

- Add a typed configuration object and separate transport, monitoring, rendering and supervision modules, while preserving one owner of LED writes.
- Define a versioned command/status protocol with optional acknowledgments and command IDs; evaluate authentication and rate limiting for the real control network.
- Add switch rediscovery and explicit interface selection, or optional inbound/outbound/multi-port measurements, after deciding what the light display should represent.
- Build a fleet dashboard or controller around the existing read-only status tool, with inventory, stale-state detection, release identity and history.
- Add staged release deployment, health-gated rollback and source-hash reporting rather than relying on syntax checks and a version string.
- Make strip geometry, brightness and animation timing configurable; consider coordinated/scheduled effects only if room-wide synchronization is a real requirement.

These suggestions are prompts for discussion, not previously requested features. Evaluate them against Pi Zero resources, dependable offline startup, event-network realities, and the operational cost of maintaining 30 sticks.

## Guidance for another AI

Treat implementation, hardware validation, deployment, and proposed work as separate statuses. Preserve offline operation and remote control during switch faults. Do not assume the old README defines current bugs, that a running service implies healthy traffic measurement, or that a version on disk identifies a running process. Ask for measured hardware and deployment facts where the document marks them unknown. Distinguish small improvements to this independent-controller design from proposals that introduce new fleet infrastructure.
