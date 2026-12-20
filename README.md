# EPS Power Module PCB

A four-layer, STM32-based electrical power system (EPS) for centralized DC power distribution, supervision and monitoring of embedded computing, sensor and communication subsystems.

**Revision A | Designed by Merugumala Rabbuni**

![EPS Power Module Rev A - angled 3D view](images/Angled%203D%20view.png)

## What this board does

The EPS accepts a battery or external DC supply, routes it through protection and switching circuitry, and distributes several voltage rails to connected devices. Two independently regulated USB-C computing outputs are intended for Raspberry Pi, while the auxiliary connectors serve microcontrollers, sensors, RF modules and communication hardware.

Use cases include embedded prototyping, laboratory instrumentation, robotics, IoT sensor hubs and non-flight-critical aerospace research prototypes, subject to appropriate hardware validation.

## Hardware

| Specification | Rev A |
|---|---|
| PCB | 185 x 120 mm; four copper layers; nominal thickness 1.6 mm |
| Supervisor | STM32G071KBT6, LQFP-32 |
| Input | 10-17 V DC battery or nominal 12 V external terminal |
| Computing outputs | Two independently regulated USB-C outputs |
| Auxiliary outputs | Four USB-A ports, 5 V and 3.3 V headers, 4 V GSM terminal, RF outputs and switched-input branch |
| Monitoring | Two INA3221 current/voltage monitors; TMP117 temperature sensor; battery voltage and NTC inputs |
| Programming | J12, 10-pin 1.27 mm SWD; SW1 reset switch |
| Control | Eight output-enable signals; telemetry and computing interface headers |

### Power interfaces

All voltages are nominal design values. Current figures are component/protection limits or USB-C advertised current, not tested continuous-load ratings.

| Connector | Nominal output | Protection/current indication |
|---|---|---|
| J4, J5 | 5.18 V each | 3 A CC advertisement per USB-C port; no 5 A USB-PD |
| J7-J10 | 5 V | 1.1 A PTC per port; shared 3.5 A eFuse design limit |
| P1-P10 | 5 V | 0.5 A PTC each |
| J13 | 5 V | 2 A PTC; shares 2.5 A eFuse design limit with P1-P10 |
| P11-P20 | 3.3 V | 0.35 A PTC each |
| J14 | 3.3 V | 1.5 A PTC; shares 3 A IC ceiling with P11-P20 |
| J6 | 4 V | 3 A regulator IC maximum |
| P21, P22 | 3.3 V RF | 0.25 A shared regulator IC maximum |
| J11 | Switched input voltage | Heater branch; load capacity unvalidated |

Input J1: 10-17 V DC. J2: nominal 12 V DC. Use only one source. J20 barrel input is **DO NOT USE** pending dedicated protection validation.

## PCB gallery

| Front view | Rear view |
|---|---|
| ![Front view](images/Front%20view.png) | ![Rear view](images/Rear%20view.png) |

### Connector-side view

![Connector-side view](images/Connector-side%20view.png)

### PCB routing

![PCB routing](images/PCB%20routing.png)

### Complete electrical schematic

![Complete electrical schematic](images/Complete%20electrical%20schematic.png)

## Project files

| File | Description |
|---|---|
| [KiCad project](EPS_Power_Module.kicad_pro) | Main project settings |
| [Schematic](EPS_Power_Module.kicad_sch) | Editable circuit design |
| [PCB layout](EPS_Power_Module.kicad_pcb) | Editable routed four-layer board |
| [Connector and STM32 pinout](docs/PINOUTS.md) | Exact reference/pin/net mappings |
| [Component inventory](docs/COMPONENTS.csv) | All 264 schematic component placements, values and footprints |
| [Net connections](docs/NET_CONNECTIONS.csv) | All 719 unique schematic pin assignments across 152 electrical nets |
| [Library inventory](docs/LIBRARIES.csv) | Symbols, footprints and 3D model dependencies |
| [Local 3D model](3dmodels/) | Project-specific power-module visual model |

## Open in KiCad

1. Install KiCad 10 and the matching standard symbol, footprint and 3D model libraries.
2. Clone or download this repository and extract it without altering the directory structure.
3. Open **EPS_Power_Module.kicad_pro**.
4. Open the schematic or PCB Editor. Use the 3D Viewer to inspect the board.
5. Use KiCad ERC, DRC and schematic-parity checks after any change.

The board contains embedded symbols and footprints. The project-local 3D model is included; the standard models are supplied by KiCad, not this repository.

## STM32 programming

The J12 SWD connector exposes the target 3.3 V reference, SWDIO, SWCLK, GND and NRST. See the exact [pin mapping](docs/PINOUTS.md#j12--swd-programming). Use a compatible ST-LINK programmer and adapter, and confirm connector orientation; pin 7 is an electrically unconnected physical position that may affect keyed-cable compatibility. Firmware is not supplied. Validate logic levels, startup behavior and safe output-control states before testing.

## CAD verification

| Check | Result |
|---|---:|
| Component placements | 264 |
| Schematic nets | 152 |
| Track segments | 3,343 |
| Vias | 671 |
| Pin assignments matched | 719 / 719 |
| DRC errors | 0 |
| ERC errors | 0 |
| Unconnected items | 0 |
| Schematic parity mismatches | 0 |

The latest Rev A rear silkscreen contains compact input/output markings and credits. Schematic, copper geometry and routing were preserved.

## Development status

This is a CAD-verified engineering prototype, not an approved production or flight-qualified board. The DRC and ERC audits still show 199 footprint and 26 symbol-library warnings. Resolve these alongside power, thermal, protection, sourcing and manufacturing reviews; complete firmware and physical testing before production or deployment. Neither Gerber files nor unverified fabrication/assembly packages are included.

## Credits

Designed by **Merugumala Rabbuni**, with Claude and ChatGPT collaboration in PCB design and technical verification.

The repository is published for viewing and evaluation. No reuse license is assigned unless explicitly added by the design owner.
