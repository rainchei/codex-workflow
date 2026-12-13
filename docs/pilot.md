# Pilot evidence and limits

This record reconstructs the approved chat decisions and observed execution. The pilot had no separate approved spec or plan files. The [reusable workflow](../README.md) adds those handoffs and moves goal activation after approval.

## Approved example

**Design.** One desktop Godot 2D scene, typed GDScript, a fixed 640 × 360 viewport, one centered 80 × 80 `ColorRect`, mouse input and an InputMap reset action. No physics, external assets or additional dependencies.

| ID | Approved behavior |
| --- | --- |
| FR-01 | Show a colored square against a contrasting background. |
| FR-02 | Start dragging on a left press inside the square. |
| FR-03 | Preserve the grab offset. |
| FR-04 | Stop on release. |
| FR-05 | Ignore presses outside the square. |
| FR-06 | R restores the original position and cancels dragging. |
| FR-07 | Keep the entire square within the viewport. |

**Approved plan.** (1) Create and smoke-test the project. (2) Test then implement dragging. (3) Test then implement reset and bounds. (4) Verify types, integration and runtime. (5) Obtain an independent review. (6) Resolve findings and reverify. The human approved the design and plan together before implementation.

## Observed environment

| Component | Evidence |
| --- | --- |
| Codex CLI 0.177.4 | Local version check. Native session tools handled Goals and delegation. CLI goal recovery was not tested. |
| Superpowers 7.1.0 | Installed skill files consulted selectively. Full formal execution and ledger procedures were not exercised. |
| Godot 4.8.stable.official.6b1d9928d | Headless checks and desktop rendering on macOS, Apple M3 Pro, compatibility renderer |
| Godogen | Local `engine-guide` and GDScript guide consulted. Package version unrecorded. Asset generation unused. |

These are observations from one environment, not minimum versions or a compatibility matrix.

## Results and lessons

- One writer demonstrated failing then passing drag, reset and bounds tests. Headless Godot initially exposed a 64 × 64 viewport. The test loaded the configured dimensions, and the desktop run confirmed the intended size. Final import, script checks, startup and both simulated input runs passed.
- The rendered square moved and the reset frame matched the initial frame byte for byte. Physical input and final human acceptance were not recorded.
- One fresh reviewer received a requirements summary and file locations, inspected source, tests and saved evidence, and reported no findings. The reviewer did not rerun Godot. Independent checks against a durable approved specification and upstream documentation were not demonstrated.
- The goal started before approval. Repeated waits triggered a blocked state. Approval authorized ordinary session implementation while the goal stayed blocked. It was marked complete directly afterward. The counter stayed at 3,318 tokens and 19 seconds. Total usage including the reviewer, savings, active goal execution through completion and cross-session recovery remain unverified.

The original local tree under `experiments/drag-reset/` is excluded from Git, including source, tests, generated scenes, caches, logs and the temporary desktop capture script. A clone carries the workflow and this evidence summary only. No pilot files are required for adoption.
