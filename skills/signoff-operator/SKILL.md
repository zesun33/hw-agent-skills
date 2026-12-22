---
name: signoff-operator
description: Specialized skill for GDSII stream-out, KLayout DRC smoke checks, Netgen LVS comparison, and Magic extraction triage. Guides agents through honest physical-verification verdicts and their limits.
---

# Inspect layout evidence

Identify the requested top cell, netlist and exact PDK revision first. Keep the raw KLayout report, extracted SPICE, reference, Netgen stdout, comparison log and JSON in the same run.

- For SKY130, verify merged cell geometry. Check power pins and use a powered reference from after clock-tree synthesis and repair. A LEF-only layout can exercise stream-out but cannot establish device connectivity.
- Require successful tool execution, a new nonempty database, and explicit marker counts. Report each finding by category. Never suppress informational markers without recording the decision.
- Use the same requested top cell on each side of LVS. Reject malformed pin counts before comparison. Correlate the final top-level verdict with JSON, both net and device totals, and property mismatches. Matching child cells alone cannot establish top-level equivalence.
- Use both a positive comparison and a negative control such as a disconnected connection. A successful Netgen process can still report a circuit mismatch. Treat missing output or contradictory verdicts as incomplete evidence.

Report the deck version and limitations. Layout checks on a teaching PDK do not establish fabrication readiness.
