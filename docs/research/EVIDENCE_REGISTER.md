# Research and evidence register

This is a **lead list**, not an assertion that all linked materials have been fully reviewed or that their findings apply to our OOLER revision.

| Lead | Type | Relevance | Verification action |
|---|---|---|---|
| [Sleepme OOLER Repair Kit C guide](https://help.sleep.me/repair-guides-ooler/ooler-repair-kit-c) | Manufacturer repair document | Reference photos and connector identifiers | Compare with reference unit's actual boards |
| [OOLER Teardown and Rebuild](https://hackaday.io/project/181039-ooler-teardown-and-rebuild) | Third-party project | Potential teardown insights | Check for substantive logs, files or outcomes |
| [NicholasKorth/BedCooler](https://github.com/NicholasKorth/BedCooler) | Independent open-source project | Bidirectional thermoelectric driver concepts | Inspect design files, errata, firmware and safety caveats |
| [opensleep/opencooler](https://github.com/opensleep/opencooler) | Independent open-source project | Thermal and hydraulic design ideas | Check build maturity and exact parts |
| [HiramNeto/Temp-Control-Mattress](https://github.com/HiramNeto/Temp-Control-Mattress) | Independent open-source project | Controller-software ideas | Audit completeness and safety functions |
| [DigiKey community OOLER TEC discussion](https://forum.digikey.com/t/chilipad-ooler-tec1-16109-equivalent/55482) | Third-party owner measurements | Possible TEC part information | Treat as model/revision-specific; reproduce carefully |
| [ChiliCube FCC filing](https://fccid.io/2ABA9-CP-CUBE-01) | Regulatory filing for a *different* product | Possible historical design context | Do **not** apply as OOLER schematic |

## Claims requiring verification

Every claim records its date, source permalink, the specific unit or revision, measurement method, evidence class (see [CONTRIBUTING](../../CONTRIBUTING.md#evidence-policy)), and what the evidence does **not** establish. Use `—` where nothing has been recorded yet; do not leave a field blank.

| Claim | Status | Evidence class | Unit / revision | Date | Source / permalink | Method | Does not establish | Evidence needed |
|---|---|---|---|---|---|---|---|---|
| Reference unit has one or two TEC modules | Unknown | Unverified | Reference unit | — | — | — | — | Direct teardown photo, markings and trace |
| TECs connected in series | Community-reported on some units | Third-party reported | Not the reference unit | — | TBD: link the specific report(s) | — | That the reference unit or any other revision is wired the same way | Continuity and harness inspection on reference unit |
| Original supply output and available capacity | Unknown | Unverified | Reference unit | — | — | — | — | PSU nameplate and verified connector mapping |
| WOP/OHP logic and fail-safe behavior | Unknown | Unverified | Reference unit | — | — | — | — | Factory component identification and safe off-line tests |
| Factory display/buttons can be reused | Unknown | Unverified | Reference unit | — | — | — | — | Pinout and protocol characterization |
| No public factory OOLER schematic exists | Not proven | Unverified | All revisions | — | — | — | — | Continued search; record scope of checked sources |
