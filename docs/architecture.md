# Architecture

![Logical architecture](../assets/architecture.svg)

The reported PetGuardian stack uses Python/FastAPI, PostgreSQL, React, REST APIs, persistent WebSockets and containerized Linux. Embedded research and Anvil Whisper are related workstreams with their own validation histories. Their end-to-end integration into PetGuardian has not been established in the evidence available for this case.

The event-monitoring component derives structured records from device telemetry, maintains delivery state and produces limited operational notifications. Persistent delivery state and stale-feed detection were part of the component design. Public diagrams deliberately omit transport configuration, endpoints and raw message formats.
