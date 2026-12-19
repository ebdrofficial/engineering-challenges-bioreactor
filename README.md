# Connected Bioreactor: Control Firmware and Live Dashboard

A small lab bioreactor that holds **temperature, pH and stirring speed** at set targets. Its controller is connected to the internet so the rig can be watched and driven from a browser. Built by Group 31 for UCL's *Engineering Challenges* module (ENGF0001).

![Dashboard running on the simulated rig](docs/images/dashboard.png)

## What it does

| Loop | Sensor | Actuator | Control |
|---|---|---|---|
| **Heating** | Thermistor | 30 W heater (PWM, capped at 60%) | PI with integral band and clamp, plus a latching 33.5 °C safety cutoff |
| **pH** | pH probe | Acid and base dosing pumps | 500 ms doses with a 10 s wait, only while the medium is mixing |
| **Stirring** | Hall-effect sensor (72 pulses/rev) | DC motor | Feed-forward plus PI on measured RPM, with anti-windup |

The dashboard shows live readings and graphs, lets you change targets and start or idle each loop, and lists every fault in one place. A separate **fault detector** watches the data stream and flags anything unusual. It only advises and never sends commands to the rig.

## How it fits together

```
 Sensors / actuators
        │
 Arduino Nano ESP32 ──UART──► ESP32 gateway ──MQTT──► UCL broker ──► main.py (laptop) ──WebSocket──► Browser dashboard
 (all control loops)          (Wi-Fi bridge)                        (bridge, fault detector,
                                                                     simulator)
```

- **The Nano owns every physical control loop.** If Wi-Fi or the laptop drops, the rig keeps itself safe.
- **The gateway** only translates between the serial link and MQTT.
- **`main.py`** serves the dashboard, relays messages between the browser and the broker, and runs the fault detector. Browsers can't speak raw MQTT on port 1883, which is why this bridge exists.
- **Simulated rig.** `interface/simulator.py` mimics the firmware's timing, interlocks and control loops, so the whole system can be demonstrated with no hardware.

## Try it (no hardware needed)

```bash
pip install -r requirements.txt
python main.py --demo
```

Open **http://localhost:8000** and choose *Simulated* in the Connection menu. To use the real rig on UCL Wi-Fi, run `python main.py --live`. The broker settings can be changed from the dashboard's Connection panel.

The dashboard also runs as a static website with the simulator inside the browser: serve `interface/web/` and open `index.html?browser-rig`.

## Repository layout

```
firmware/
  bioreactor_main/     Nano ESP32 controller: heating, pH and stirring loops, safety interlocks
  gateway/             ESP32 UART ↔ MQTT gateway (+ protocol unit test)
  prototypes/          Stand-alone sketches the final firmware was built from
interface/             Python bridge, data model, fault detector, simulator, calibration
  web/                 The dashboard (HTML/CSS/JS)
protocol/              JSON Schemas and examples for every message (see docs/PROTOCOL.md)
tests/                 Python tests plus native C++ tests of the controller and wire format
tools/
  package_release.py   Builds the clean download for submission
  check_*.py           Browser and release checks
  broker-checks/       Small scripts for testing MQTT connectivity (UCL broker and a public one)
prototypes/            Earlier versions of the dashboard, kept for reference
docs/                  Protocol notes and images
main.py                Start here
```

## Message protocol

Every message is versioned JSON (`"v": 1`) under the topic root `group31/bioreactor/`:

| Topic | Direction | Contents |
|---|---|---|
| `telemetry` | rig → dashboard | readings, targets, actuator outputs, validity, run state and faults |
| `command` | dashboard → rig | `setpoints`, `start`, `idle`, `reset_faults`, `stir_pwm` |
| `ack` | rig → dashboard | confirms or rejects each command by `id` |
| `status`, `alerts` | bridge → dashboard | connection state and fault-detector alerts |

Commands carry the rig's `boot_id` and an expiry time, so a stale command is never applied after a reboot. See [docs/PROTOCOL.md](docs/PROTOCOL.md) and the schemas in [`protocol/`](protocol/).

## Tests

```bash
python -m pytest tests
```

These cover the protocol validation, the bridge and transport, the simulator meeting the brief's targets, and the release package. `tests/controller_native_run.py` and `tests/wire_integration_run.py` compile the real firmware headers with a host C++ compiler and test them off-device.

## Team

Group 31, UCL Engineering Challenges 2026. Contributors: I-Kai Huang, Ismail Qamar, Tommy Yan, Ebaad Rehman.

Ebaad built the first versions of the browser dashboard: the live tiles and graphs, the setpoint controls with confirmation, the unified errors table, CSV export, and a fake ESP32 for testing without hardware. They are kept in [`prototypes/`](prototypes/).

Forked from [kaihuang1425/engineering-challenges-bioreactor](https://github.com/kaihuang1425/engineering-challenges-bioreactor).
