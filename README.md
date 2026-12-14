<a id="top"></a>

<div align="center">

[![Deutsch](https://img.shields.io/badge/🇩🇪_Deutsch-24292f?style=for-the-badge)](#deutsch)
[![English](https://img.shields.io/badge/🇬🇧_English-24292f?style=for-the-badge)](#english)

</div>

---

<a id="deutsch"></a>

<a id="imu-robotic-arm"></a>

# IMU-Controlled Robotic Arm

Ein tragbarer Controller überträgt Armbewegungen auf einen modifizierten
Adeept-5-DOF-Roboterarm. Drei `BNO055`-IMUs erfassen Hand, Unterarm und Oberarm;
ein Potentiometer steuert den Greifer.

## Systemarchitektur

Der Prototyp besitzt zwei bewusst getrennte Datenpfade:

![Steuerpfad vom Controller zu den Servos und separater Debug- und Digital-Twin-Pfad über MQTT](docs/system-architecture-de.svg)

Der Debug-/Twin-Stack ist ein aktiver Bestandteil des Projekts. Er beobachtet
und visualisiert den Sensorstrom, liegt aber nicht im realen Servo-Steuerpfad.

<a id="de-demos"></a>

## Demos

### Realer Prototyp

<img src="docs/photos/readme/2026-05-10_robotarm_live_demo.gif" alt="Der real aufgebaute Roboterarm in Bewegung" width="540">

### ROS-2-Digital-Twin

<img src="docs/photos/readme/ros-2.gif" alt="Darstellung des digitalen Zwillings in ROS 2" width="540">

<a id="de-aktueller-stand"></a>

## Aktueller Stand

- Der vollständige Funk- und `I2C`-Pfad wurde am realen Prototyp getestet.
- `Live-I2C` und alle Live-Achsen bleiben im Repo-Default deaktiviert und werden
  nur bewusst per Compile-Flags aktiviert.
- Controller, Receiver-Default, Receiver-Live und Arduino-Sketch wurden mit den
  in [docs/BUILD.md](docs/BUILD.md#deutsch) festgehaltenen Versionen kompiliert.
- Bridge, `MQTT`, Dashboard, `MCP` und `ROS 2` bilden den aktiven Debug-/Twin-Pfad.
- Der Prototyp besitzt keine formale Produktiv-, Safety- oder Security-Freigabe.

Wichtig: Das Mapping des realen Arms und das Mapping der digitalen Zwillinge
sind derzeit nicht identisch. Die jeweiligen Implementierungen und Grenzen
sind in [docs/PROTOCOL.md](docs/PROTOCOL.md#deutsch) dokumentiert.

<a id="de-repository"></a>

## Repository

- `firmware/`: aktive Controller-, Receiver-, Bridge- und Arduino-Firmware
- `firmware/archive/`: historische ESP-NOW-, UART- und Bring-up-Sketches
- `dashboard/`: Web-Dashboard und MQTT-MCP-Werkzeuge
- `ros2/`: ROS-2-Digital-Twin, Live-Monitor, Recorder und Replay
- `calibration/`: aktuelle Sensor-, Referenz- und Mappingdaten
- `docs/`: Hardware-, Protokoll-, Build- und Testdokumentation
- `tests/`: statische Guards für zeitkritische Firmwarepfade
- `scripts/`: lokale Pflege-, Sync- und Secret-Scan-Helfer
- `official_downloads/`: Herstellerlinks und Herkunftshinweise, kein Build-Input

<a id="de-einstieg"></a>

## Einstieg

> [!WARNING]
> **Der standardmäßige `I2C`-Test-Sweep bewegt den Arm automatisch.** Der
> Software-Stop an `GPIO21` hält den Test-Sweep nicht an. Dieser Modus ist
> keine Safety-Freigabe. Lies [SAFETY.md](SAFETY.md#deutsch) vor dem Einschalten.

1. [docs/BUILD.md](docs/BUILD.md#deutsch) für Toolchain, Abhängigkeiten und Builds
2. [docs/HARDWARE.md](docs/HARDWARE.md#deutsch) für Pins, Verdrahtung und Servolimits
3. [docs/PROTOCOL.md](docs/PROTOCOL.md#deutsch) für Steuer- und Debugdatenpfade
4. [calibration/README.md](calibration/README.md) für Referenzpose und Mapping
5. [SAFETY.md](SAFETY.md#deutsch) vor jeder Bewegung am realen Arm
6. [SECURITY.md](SECURITY.md#deutsch) vor Netz-, MQTT-, MCP- oder OTA-Betrieb
7. [docs/TESTING.md](docs/TESTING.md#deutsch) für bestätigte und noch offene Nachweise
8. [dashboard/README.md](dashboard/README.md) und [ros2/README.md](ros2/README.md)
   für den Debug-/Twin-Stack

<a id="de-sicherheitsgrenze"></a>

## Sicherheitsgrenze

Der Taster an `GPIO21` ist ein Software-Notaus-Request. Er trennt weder die
Servoversorgung noch das Drehmoment und ist kein fail-safe Hardware-Notaus.
Timeout- und Neutralverhalten fahren Zielwerte über die vorhandene
Slew-Begrenzung an. Details stehen in [SAFETY.md](SAFETY.md#deutsch).

<a id="de-lokale-konfiguration"></a>

## Lokale Konfiguration

Echte MAC-Adressen, WLAN-/MQTT-Zugangsdaten, Schlüssel und lokale Pfade werden
nicht eingecheckt. Für Controller und Bridge existieren Templates; lokale
Dateien enden auf `*.local.*` und bleiben durch `.gitignore` ausgeschlossen.

Vor einem Push:

```bash
tr -d '\r' < scripts/secret_scan.sh | bash -s -- --tracked
```

<a id="de-lizenz"></a>

## Lizenz

Projekt-eigene Inhalte stehen unter der [Apache License 2.0](LICENSE.md).
Verlinktes Hersteller- und Drittmaterial behält seine jeweiligen Lizenz- und
Urheberrechtsbedingungen.

<div align="center">

[![Nach oben](https://img.shields.io/badge/⬆_Nach_oben-24292f?style=for-the-badge)](#top)

</div>

---

<a id="english"></a>

<a id="imu-robotic-arm-english"></a>

# IMU-Controlled Robotic Arm

A wearable controller transfers arm movements to a modified Adeept 5-DOF
robotic arm. Three `BNO055` IMUs track the hand, forearm, and upper arm; a
potentiometer controls the gripper.

## System Architecture

The prototype has two deliberately separated data paths:

![Control path from the controller to the servos and separate debug and digital twin path over MQTT](docs/system-architecture-en.svg)

The debug/digital-twin stack is an active part of the project. It observes and
visualizes the sensor stream, but it is not part of the real servo-control path.

<a id="en-demos"></a>

## Demos

### Physical Prototype

<img src="docs/photos/readme/2026-05-10_robotarm_live_demo.gif" alt="The physical robotic arm in motion" width="540">

### ROS 2 Digital Twin

<img src="docs/photos/readme/ros-2.gif" alt="The digital twin displayed in ROS 2" width="540">

<a id="en-current-status"></a>

## Current Status

- The complete radio and `I2C` path has been tested on the real prototype.
- `Live I2C` and all live axes remain disabled in the repository defaults and
  are enabled deliberately through compile flags only.
- The controller, receiver default, receiver live configuration, and Arduino
  sketch were compiled with the versions recorded in [docs/BUILD.md](docs/BUILD.md#english).
- The bridge, `MQTT`, dashboard, `MCP`, and `ROS 2` form the active debug/digital-twin path.
- The prototype has no formal production, safety, or security approval.

Important: The real-arm mapping and the digital-twin mapping are currently not
identical. Their respective implementations and limitations are documented in
[docs/PROTOCOL.md](docs/PROTOCOL.md#english).

<a id="en-repository"></a>

## Repository

- `firmware/`: active controller, receiver, bridge, and Arduino firmware
- `firmware/archive/`: historical ESP-NOW, UART, and bring-up sketches
- `dashboard/`: web dashboard and MQTT MCP tools
- `ros2/`: ROS 2 digital twin, live monitor, recorder, and replay
- `calibration/`: current sensor, reference, and mapping data
- `docs/`: hardware, protocol, build, and test documentation
- `tests/`: static guards for time-critical firmware paths
- `scripts/`: local maintenance, synchronization, and secret-scan helpers
- `official_downloads/`: manufacturer links and provenance notes, not a build input

<a id="en-getting-started"></a>

## Getting Started

> [!WARNING]
> **The default `I2C` test sweep moves the arm automatically.** The software
> stop on `GPIO21` does not stop the test sweep. This mode is not a safety
> approval. Read [SAFETY.md](SAFETY.md#english) before powering on.

1. [docs/BUILD.md](docs/BUILD.md#english) for the toolchain, dependencies, and builds
2. [docs/HARDWARE.md](docs/HARDWARE.md#english) for pins, wiring, and servo limits
3. [docs/PROTOCOL.md](docs/PROTOCOL.md#english) for control and debug data paths
4. [calibration/README.md](calibration/README.md) for the reference pose and mapping
5. [SAFETY.md](SAFETY.md#english) before moving the real arm
6. [SECURITY.md](SECURITY.md#english) before operating networking, MQTT, MCP, or OTA
7. [docs/TESTING.md](docs/TESTING.md#english) for confirmed and outstanding evidence
8. [dashboard/README.md](dashboard/README.md) and [ros2/README.md](ros2/README.md)
   for the debug/digital-twin stack

<a id="en-safety-boundary"></a>

## Safety Boundary

The button on `GPIO21` is a software emergency-stop request. It disconnects
neither servo power nor torque and is not a fail-safe hardware emergency stop.
Timeout and neutral behavior approach their targets through the existing slew
limit. See [SAFETY.md](SAFETY.md#english) for details.

<a id="en-local-configuration"></a>

## Local Configuration

Real MAC addresses, WiFi/MQTT credentials, keys, and local paths are not
committed. Templates are available for the controller and bridge; local files
end in `*.local.*` and remain excluded through `.gitignore`.

Before pushing:

```bash
tr -d '\r' < scripts/secret_scan.sh | bash -s -- --tracked
```

<a id="en-license"></a>

## License

Project-owned content is available under the [Apache License 2.0](LICENSE.md).
Linked manufacturer and third-party material retains its respective licensing
and copyright terms.

<div align="center">

[![Back to top](https://img.shields.io/badge/⬆_Back_to_top-24292f?style=for-the-badge)](#top)

</div>
