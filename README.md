<p align="center"><img src="assets/banner.svg" alt="Guardian — Embedded systems and event engineering" width="100%"></p>

# Guardian / PetGuardian

**An applied IoT research and product-development initiative focused on reliable device integration and event observability.**

Guardian explores how embedded devices can be integrated into a modern software platform while preserving uncertainty, privacy and operational reliability. This case distinguishes the PetGuardian platform from the independently developed Anvil Whisper event-monitoring component and camera firmware research.

> Technical showcase, not a public surveillance tool or deployment guide. Research and development baseline: December 2026; selected component tests: August 2026.

## 01 / Engineering challenge

Embedded devices may expose incomplete interfaces, inconsistent event semantics and delayed telemetry. A reliable integration must distinguish directly observed facts from derived states, tolerate delivery delays and avoid attributing device activity to people.

## 02 / Architecture

![Conceptual architecture](assets/architecture.svg)

| Workstream | Responsibility | Status |
|---|---|---|
| PetGuardian | Web platform, device connectivity and application APIs | In development |
| Embedded research | Firmware and event semantics analysis | Experimental research |
| Anvil Whisper | Structured event processing and operational notifications | Component tested with real device events |

PetGuardian's reported technology stack includes Python, FastAPI, PostgreSQL, React, REST APIs, persistent WebSockets and containerized Linux. The diagram is a logical view of related workstreams, not a claim that all integrations are deployed together.

## 03 / Event engineering

![Event processing lifecycle](assets/event-lifecycle.svg)

The research emphasizes structured events, separate observed and device timestamps, conservative state derivation, duplicate suppression and explicit handling of stale data. Notifications are operational signals, not evidence of a person's identity or behavior.

## 04 / Selected validation

| Observation | Scope |
|---|---|
| Eight component tests passed in an August 2026 validation run | Test-suite result, not comprehensive coverage |
| Real device input exercised event parsing and notification delivery | Component-level observation |
| Repeated related signals were consolidated | Debounce behavior observed in a controlled test |
| Concurrent logical connections were observed from a single test device | Connection counts do not establish device or human counts |

## 05 / Responsible engineering

Restrict integrations to devices and data that the operator is authorized to access. Minimize retained information, keep notifications limited to necessary operational signals and avoid identity inference. This showcase excludes raw logs, personal activity, device access instructions, internal addresses, firmware offsets and implementation details that could facilitate unauthorized monitoring.

## 06 / Documentation

- [Project background](docs/project-background.md)
- [Architecture](docs/architecture.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Validation](docs/validation.md)
- [Known limitations](docs/known-limitations.md)
- [Roadmap](docs/roadmap.md)

## 07 / Related work

[Blacksmith Infrastructure](https://github.com/hknorst/blacksmith-infrastructure-showcase) · [Knorst Labs](https://knorstlabs.com) · [Engineering portfolio](https://github.com/hknorst)

This repository documents engineering work; proprietary code and device data are not included.
