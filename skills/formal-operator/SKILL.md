---
name: formal-operator
description: Specialized skill for formal property verification with SymbiYosys (smtbmc+z3). Guides agents through authoring SVA properties, choosing BMC bounds, interpreting PROVEN/FAILED/UNKNOWN verdicts, and triaging counterexamples.
---

# Check properties and interpret counterexamples

Start by identifying each property, its sampling edge, reset polarity and assumptions. Confirm that assertions survived preprocessing. Use `FORMAL` when needed to separate solver-only constructs. Check reachability and guard against vacuous implications. Use a deliberately incorrect property as a negative control.

| Verdict | Interpretation |
|---|---|
| BOUNDED_PASS | No counterexample through the declared BMC depth. Record the engine and depth. |
| PROVEN | Proof mode completed successfully. State the actual assumptions and obligations. |
| FAILED | Inspect the first failing trace, reset and stimulus. Reproduce the failure before designing a correction. |
| UNKNOWN or TIMEOUT | Preserve diagnostics and report the result as inconclusive. |
| ERROR | Check input files, contradictory summaries, assertion count and tool execution. |

Keep the original bound fixed when comparing repairs. A shorter run is a separate experiment. Preserve traces from the failed run before rerunning the tool. Check that directed simulation and formal properties cover compatible behavior.
