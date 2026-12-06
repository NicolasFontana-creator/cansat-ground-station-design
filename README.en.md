# CanSat Ground Station and Communications System Design

[Español](README.md) · [English](README.en.md)

CanSat Universitario 2026–2027 · Universidad Tecnológica Nacional, Facultad Regional Paraná · CONAE. Preliminary Design Review (PDR), revision 2.0, 20 November 2026.

The UTN-FRP team designed the mission. Nicolás Fontana was responsible for Ground Station & Communications, covering RF analysis, link budgeting, antenna selection and ground station design. The station must receive telemetry throughout descent, record the data and verify commands sent from the ground.

The preliminary choice is a fixed G1, preferably upwind, 800–1000 m from the launch point where authorized. At 673 m apogee, 5 m/s drift and +10 dBm, the modeled minimum across 24 headings is 9.9 dB at 800 m and 10.1 dB at 1000 m. At 200 m it drops to −17.6 dB. A patch is a siting contingency, but its 5.2 dB margin at 200 m also misses the threshold. At 8 m/s drift the model requires 900 m to maintain 6 dB with G1 in every direction.

Module identification, permitted power and channel, VNA matching measurements, field range and coverage, endurance, sunlight readability, telemetry and software tests remain open. The PDR provides no flight logs or measured reception rates.

![Modeled patterns and minimum margin versus distance](assets/figures/margin.webp)

*Figure 4. Modeled patterns and minimum margin versus distance · PDR 2.0.*

## Technical documentation (Spanish)

- [Ground station and two-way link](docs/ground-station.md)
- [RF link budget and geometry](docs/rf-link-budget.md)
- [Antenna patterns, drift and selection](docs/antenna-analysis.md)
- [Telemetry and commands](docs/telemetry.md)
- [GCS software architecture](docs/software-architecture.md)
- [Preliminary decision and outstanding tests](docs/validation.md)
- [Requirements traceability](docs/requirements.md)
- [Sources and figures](references/README.md)
