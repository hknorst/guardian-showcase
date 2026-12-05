# Engineering decisions

| Decision | Rationale | Trade-off |
|---|---|---|
| Separate observed facts from derived states | Avoid overstating what telemetry establishes | More explicit uncertainty in downstream consumers |
| Preserve device and observation timestamps | Delayed delivery can distort event ordering | Clock and timezone handling require care |
| Use structured event records | Support reproducible parsing and validation | Schema evolution must be managed |
| Consolidate repeated signals | Reduce notification noise | Thresholds require controlled testing |
| Detect stale feeds | Missing data is not evidence of normal operation | Consumers must handle unknown state |
| Minimize exported data | Reduce privacy and security exposure | Less diagnostic context in public artifacts |

The firmware research used static analysis and controlled observations to test interpretations. No firmware modification or device-access procedure is supplied here.
