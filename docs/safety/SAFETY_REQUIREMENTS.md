# Preliminary safety requirements

**Status:** engineering requirements proposed for validation; this file is not a certification or evidence of safety.

1. **Power loss:** TEC drive must default OFF on startup, MCU reset, loss of power or cable disconnection.
2. **Independent thermal cutoff:** A separate, fail-safe protection path must remove TEC power if any relevant thermal surface exceeds a verified safe limit. The proposed logic must not depend only on Wi-Fi, the ESP32, or an application loop.
3. **Circulation:** TEC drive must be inhibited without independently verified effective water flow. A full reservoir alone does not prove flow.
4. **Sensor fault:** Open, shorted, disconnected and implausible sensors must drive a safe state.
5. **Fan / heat rejection:** Lost airflow or excessive heatsink temperature must disable the TEC stage.
6. **Electrical:** Rated isolation, fusing, conductor gauge, connectors, strain relief, leakage risk, thermal derating and protective earthing must be verified for the final assembly.
7. **Water:** Leak, spill, condensation and long-duration tubing failure scenarios must be assessed and tested without exposing a user to mains power.
8. **Unattended operation:** Prohibited until independent protection and failure injection are validated for the exact enclosure configuration.
9. **Hardware change control:** Any board, PSU, TEC or harness revision invalidates affected test evidence until reassessed.

## Required future validation

Define measurable thresholds and protocols for: overheat, fan stall, pump stall/blocked tubing, low water, disconnected sensors, stuck output, watchdog timeout, MCU reset and power interruption, short circuits, polarity errors, condensation, leakage, and multi-hour controlled thermal cycling.
