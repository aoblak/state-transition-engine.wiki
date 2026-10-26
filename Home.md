# Welcome to state-transition-engine

state-transition-engine is a TypeScript framework for evaluating state changes against ordered rules and invariants. It returns auditable outcomes with provenance and a decision trace. The package separates transition mechanics from the caller’s domain logic.

## Start in a checkout

Node.js 20 or newer is required. Install the locked dependencies, then build and run the project checks:

```sh
npm ci
npm run build
npm test
```

The minimal example in the repository README imports StateTransitionEngine from state-transition-engine. Rules are evaluated in declaration order; the first complete match is selected. Invariants decide whether its candidate state can be committed. Outcomes are applied, no-match, or rejected; callback/runtime errors are raised as TransitionExecutionError.

Transition callbacks are expected to be pure observers or return new state objects. The engine does not deep-clone or sandbox caller-owned objects, so mutating inputs inside a callback can affect them even when a candidate is rejected. See the README for the full API, example, provenance fields, and callback contract.