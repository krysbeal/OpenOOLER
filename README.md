# OpenOOLER

**An independent, experimental open-hardware project to make existing ChiliSleep OOLER systems repairable.**

> **Project status: research and characterization only.** No replacement controller has been built, tested, or qualified by this project. Do not use experimental electronics in unattended or overnight operation. This repository is not a repair instruction for a powered-on open appliance.

## Mission

Reuse the original OOLER enclosure and as many serviceable original components as possible: reservoir, tubing, water block, heatsink, Peltier devices, pump, fan, sensors, harnesses, and accessible mounting points. Replace proprietary control electronics only when the electrical interfaces and safety requirements are understood. Make a revision-aware conversion that other owners can reproduce with documented components, firmware, schematics, measurements, and validation evidence.

## What is confirmed about the reference unit?

- Before installing Sleepme Repair Kit C, the reference unit powered on but did not heat or cool.
- After installing Kit C, the reference unit has no apparent power-up activity (no lights, fan, or sound).
- The cause of either failure has **not** been established.
- The owner has a multimeter and is willing to record power-disconnected measurements.

**Do not infer from this history that the original Peltier devices, power supply, control board, or thermal protection are defective.**

## Design goals

1. Fit the factory case, ideally using factory mounting points and unmodified harnesses.
2. Preserve verified, serviceable mechanical and thermal hardware.
3. Keep the design local-first, repairable, and well-documented.
4. Handle hardware revisions explicitly; no universal pinout or TEC specification is assumed.
5. Use normally-off power control, independent overtemperature protection, verified fluid circulation and appropriate electrical isolation.
6. Publish a repeatable bill of materials, assembly process, fault-injection test results, and performance measurements before claiming a working conversion.

## Initial roadmap

- [ ] Record identifiers and photograph the reference unit and original/Kit C PCBs.
- [ ] Trace the **unpowered** low-voltage harnesses and identify loads and sensor interfaces.
- [ ] Characterize thermoelectric modules, pump, fan, thermal protection and supply ratings.
- [ ] Create revision-specific connector diagrams and annotated photographs.
- [ ] Complete hazards analysis and define independent fail-safe behavior.
- [ ] Choose tested driver/control architecture from measured loads.
- [ ] Bench validate with a current-limited, isolated DC supply, disconnected from the mattress.
- [ ] Establish endurance, fault shutdown, leak, condensation and thermal performance evidence.
- [ ] Produce a reproducible conversion guide for a verified hardware revision.

## Documentation

- [Project charter](docs/PROJECT_CHARTER.md)
- [Hardware inventory](docs/hardware/INVENTORY_TEMPLATE.md)
- [Connection map template](docs/hardware/CONNECTOR_TEMPLATE.md)
- [Research evidence register](docs/research/EVIDENCE_REGISTER.md)
- [Characterization checklist](docs/testing/CHARACTERIZATION.md)
- [Photo index](docs/testing/PHOTO_INDEX.md)
- [Safety and test log](docs/testing/TEST_LOG.md)
- [Safety requirements](docs/safety/SAFETY_REQUIREMENTS.md)
- [Contributor guidelines](CONTRIBUTING.md)

## Attribution and trademark

OpenOOLER is an independent community project and is not affiliated with, sponsored by, or endorsed by Sleepme, ChiliSleep or their affiliates. OOLER is a trademark of its respective owner. Naming and branding should be reviewed before selling or distributing physical kits.

## Licensing

**Not yet selected.** A deliberate decision is needed on source-code, documentation and hardware-design licenses before accepting substantial external contributions. In the absence of a license, files are not automatically licensed for reuse or redistribution.
