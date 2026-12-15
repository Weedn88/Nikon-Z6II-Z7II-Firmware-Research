# Native control comparison and temporary AF-area requirements

The principal development target is the Z6 II. The Z7 II references establish useful comparative source evidence, but do not validate native Z6 II behavior.

## Native control windows

AP-021 reports eight 96-byte windows with normalized instruction-shape similarity 1.0. AP-024 separately examines the property implementation candidates.

| Working role | Equal byte positions out of 96 |
|---|---:|
| Property getter wrapper candidate | 60 |
| Property setter wrapper | 69 |
| AF shortcut guard | 96 |
| Dial refresh | 94 |
| Dial input | 94 |
| Tracking state | 91 |
| Tracking entry | 88 |
| Tracking cancellation | 83 |
| Property getter implementation candidate (AP-024) | 90 |
| Property setter implementation candidate (AP-024) | 90 |

These are paired static observations. AP-021 reports no aligned absolute pointer hits for its eight pairs; it does not exclude direct, relative or dynamically created references. All corresponding ABI-verification flags remain false. AP-024 adds bounded direct-call observations; neither package establishes a complete control-flow contract.

## Input reference behavior

The Z7 II binding reference records five groups of 84 assignments (420). The Z6 II native equivalents require separate validation. The Argus reference distinguishes short presses, a double-click interval of 400 ms and a hold threshold of 450 ms, with half-press confirmation. These describe existing upstream gesture logic, not the requested temporary AF-area override.

The Z7 II shortcut defers press requests to an update context; the requested Hold/Release semantics include a distinct release restoration path and safe cancellation across profile changes. A working shortcut alone does not establish that behavior.

## Proposed acceptance contract

The AP-033 requirement record defines ten cases. These are not test results.

| ID | Condition | Expected behavior |
|---|---|---|
| AF01 | Configured button pressed | Capture the original AF-area state once |
| AF02 | Button remains held | Use the temporary AF area |
| AF03 | Repeated key-down | Preserve the first saved state |
| AF04 | Release | Restore the saved state exactly once |
| AF05 | Native AF-ON assigned | Preserve configured native autofocus behavior |
| AF06 | Menu, playback or shooting-mode transition | Safely cancel the override |
| AF07 | Property update fails | Abort without corrupting persistent settings |
| AF08 | U1/U2/U3 changes while held | Never restore stale state into the new profile |
| AF09 | Competing AF-area change | Arbitrate ownership explicitly |
| AF10 | Release event missing or module disabled | Defined cancellation and native fallback |

```mermaid
flowchart TD
  A[Native AF state] -->|Eligible press| B[Snapshot once]
  B --> C[Temporary override requested]
  C -->|Successful update| D[Held state]
  D -->|Repeated press| D
  D -->|Release| E[Restore once]
  C -->|Failure| F[Safe cancellation]
  D -->|Context change or ownership conflict| F
  E --> A
  F --> G[Valid current-context native state]
```

This diagram illustrates requirements, not implemented firmware. The current-context fallback must not overwrite newly selected profile settings.

Both the native input contract and property contract are unverified. AP-033 records zero executed cases for the complete temporary override. Source evidence, a matched static function window and a tested state machine would each establish different aspects of the problem.

[AF and controls](autofocus-controls.md) · [Integration research](../integration/README.md) · [Validation](../validation/README.md)

## Targeted native-interface review (AP-039-R1)

Twenty source files were reviewed across six groups: native Z6 II AF (2), Argus native menus (1), xioi native menus (2), Z7 II AF selection (4), native Z7 II input (4), and custom AF area (7). Eight stock anchors were inspected, but none establishes a complete native call contract. The Argus physical AF-ON/half-press polling logic is a useful native reference; its existing gestures do not implement a temporary area override. Z7 II logical input projection and GUI-context deferred selection are architectural references, not transplantable native addresses. Some native menu callback references are immediate-return stubs rather than general API functions.

The ten added interface requirements distinguish physical input, logical events, AF property read, AF property write, restoration, GUI context, menu ownership, feature registry, abort events and preservation of native AF-ON. Custom-wide-area geometry and presets must be calibrated for the Z6 II; detector class selection, inference, and native AF tracking are separate responsibilities. Neither the prior AF01–AF10 acceptance cases nor complete native call contracts were executed in this review.

### AP-039-R1 native anchor comparison

| Z6 II source pointer | Normalized address | Static observation |
|---|---|---|
| 0x1022ce23 | 0x1022ce22 | Button-state candidate; preliminary calls and conditional native continuation |
| 0x10639c5b | 0x10639c5a | Label-entry candidate; index scaled by 12 |
| 0x1063e0c1 | 0x1063e0c0 | Callback candidate |
| 0x1063e0cd | 0x1063e0cc | Callback candidate |
| 0x1063e0d9 | 0x1063e0d8 | Immediate return |
| 0x1063e0dd | 0x1063e0dc | Immediate return |
| 0x1063e0df | 0x1063e0de | Callback candidate |
| 0x1063e105 | 0x1063e104 | Callback candidate |

For all eight, function boundary, parameter contract and native execution flags remain false. Argus uses the native button query with physical AF-ON and half-press codes; the Z7 II logical Fn1/Fn2 property references (0x1145 and 0x114a) must not be assigned to Z6 II without validation.

| Requirement ID | Required contract |
|---|---|
| N01 | Physical input state and edges |
| N02 | Logical assignment and native event routing |
| N03 | Read current AF area and focus state |
| N04 | Change AF area without disturbing native AF |
| N05 | Restore the saved area exactly once |
| N06 | Correct task and property update context |
| N07 | One shared menu owner |
| N08 | Registry preflight, installation and failure reporting |
| N09 | Safe cancellation on menu, playback or profile changes |
| N10 | Preserve native focus activation |

All ten are validation requirements, not selected implementations. No new native tests were performed. The complete AF01–AF10 acceptance contract remains separate.

## Z6 II runtime evidence update (D11-R3E–R3L, 2026-12-15)

The [new Z6 II runtime study](z6ii-qemu-af-runtime.md) supplements the historical AP-021/AP-024/AP-033/AP-039-R1 assessments. QMP/GDB snapshots identify AF-ON and Fn1 in the emulated Ex-MCU status structure at 0xC25D6FC0 (word 0, masks 0x00200000 and 0x00004000 respectively, active high). N01 now has dynamic guest-state evidence. N03/N04 have partial native runtime evidence: a focus read of 2 and a setter success return for area property 0x056C, value 4. Submode acceptance, readback, native call context, tracking semantics, logical assignment, physical hardware and complete AF01–AF10 remain open. The older GPIO candidate showed no change in the tested QEMU input sequence; this does not refute its physical-camera use. The periodic dispatcher callback is not an identified AF-ON hook. No acceptance gate is closed solely by these results.
