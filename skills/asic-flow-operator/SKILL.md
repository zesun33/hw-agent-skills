---
name: asic-flow-operator
description: Specialized skill for executing and debugging digital ASIC physical design flows (OpenROAD, OpenLane, Sky130). Guides agents through stage transitions from synthesis to floorplanning, placement, clock tree synthesis (CTS), routing, timing closure, and DRC/LVS physical verification.
---

# ASIC flow operator

Start from the top module, source hashes, testbench, target library and requested period. Keep those inputs fixed. Run the smallest failing check first. Collect a reproducer and read its diagnostics before editing RTL.

1. Review reset, latch and width findings. Require an executed behavioral test with explicit completion. Record the number of skipped cases and any failure.
2. Run formal checks on reachable properties. Report a bounded check with its exact depth. Reserve PROVEN for completed proof mode.
3. Map synthesis to the intended Liberty library. Preserve the mapped netlist. Validate every exported SPICE instance against the library port order and power pins.
4. Require a real clock on the intended port and constrained paths. Examine setup and hold separately. Changing the period creates a new experiment. Fixing hold requires attention to data delays and clock skew.
5. Separate floorplan utilization from placement density. Compare core area, paths, parasitic source and routing outcomes under identical constraints.
6. For SKY130 require fresh detailed routes, extracted SPEF, power connections and post-CTS reference. Inspect the merged layout, DRC markers and full top-level LVS verdict. For Nangate45 label the geometry check as abstract.

With agentic-asic schema 2 use the original requirements and stage statuses. Run `asic audit <run.json> --requirements <original.json>` to check the stored evidence. A successful alternative cannot replace a failed original. Explain the scope and every inconclusive result.
