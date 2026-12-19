# Message protocol (v1)

All messages are JSON objects with `"v": 1`. The machine-readable contract lives in [`protocol/`](../protocol/):

- [`telemetry.schema.json`](../protocol/telemetry.schema.json) and [example](../protocol/telemetry.example.json)
- [`command.schema.json`](../protocol/command.schema.json) and [example](../protocol/command.example.json)

`interface/protocol.py` validates strictly: no numeric coercion, so `true`, `"30"`, `null`, `NaN` and `Infinity` are rejected as setpoints.

## Topics

Topic root: `group31/bioreactor` (configurable from the dashboard).

| Suffix | Publisher | Purpose |
|---|---|---|
| `telemetry` | gateway (from the Nano) | Periodic state: `temp`, `ph`, `rpm`, targets `sp_*`, outputs `heater`, `motor`, `acid`, `base`, `valid`, `run`, `mixing`, `stir_mode`, `faults` |
| `command` | dashboard bridge | `action` ∈ `setpoints`, `start`, `idle`, `reset_faults`, `stir_pwm`. `target` ∈ `all`, `heat`, `ph`, `stir` |
| `ack` | gateway | Result for a command `id` |
| `setpoints/set` | legacy | Kept for the early dashboard prototypes |
| `status`, `alerts` | bridge | Connection state and fault-detector alerts |

## Safety rules

- Each command carries the `boot_id` of the Nano it was meant for and an `expires_uptime_ms`. The Nano ignores commands for a previous boot or past their expiry.
- Setting a target never starts an actuator. Only `start` does.
- Faults latch until `reset_faults`, and a reset never restarts a loop.
- The fault detector is advisory. It publishes alerts only, never commands.
