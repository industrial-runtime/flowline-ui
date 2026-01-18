# Flowline UI

Flowline UI is the **operator-facing application** for guided workflows.
It is **reactive**: it renders the state provided by the runtime and only offers allowed actions.

## Responsibilities
- Display current step and instructions
- Present only allowed actions (guided workflow)
- Provide clear feedback and error visibility
- Support accessibility and reduced cognitive load

## Non-Responsibilities
- No process decisions (runtime/core decide)
- No hidden state machine logic
- No hardware/protocol logic

## Documentation
Architecture and decisions: see `flowline-docs`.

## License
Apache License 2.0
