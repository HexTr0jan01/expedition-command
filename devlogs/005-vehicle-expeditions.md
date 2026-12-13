# Development diary 005 — From foot travel to vehicle expeditions
12–13 December 2026. Retrospective from Expedition Command conversation reports; original videos, logs, binaries and source not independently re-inspected here.

## v0.2.4 — Threadline + Cargo
The field-trial direction was natural survival play (Operation Trailblazer): following across terrain and through interiors, salvage transfers, rallying around vehicles and persistence. Previous reported baseline: 22 breadcrumb restarts, 8 navigation timeouts, 40 movement stalls; do not compare these directly with differently timed trials. Cargo supports transfers of individual items, ten items and full stacks within approximately 5 m; equipment and quest items excluded in initial design. Exact Playtest 004/005 results not recovered for this record.

## v0.2.5 — Vehicle integration
Reported implementation: vehicle-relative routes, taught entrances, seat reservations, cargo distribution and HUD redesign. No jetpack command found. Offline checks reportedly passed.
Playtest 006: vehicle registration, route recording, rally and automatic rejoining passed; all three arrived at parking rally. Cargo quantities reported: Finch 187, Mercer 15 (202 total units). Ship/rover boarding failed; two seat-assignment exceptions. Cargo persistence remains unverified.

## v0.2.6 — Crossing, seating and readability
Reported implementation: terrain/grid crossing, controlled jumps, seat fixes, sequential boarding, disembark recovery, entrance locks, diagnostics, navy/gold/off-white/coral HUD. Automated checks reportedly passed.
Playtest 007: creator explicitly preferred the new HUD colours; route visualisation, entrance locking and exterior rally passed. Crossing failed at P4 (~2.95–2.97 m, 0.80 m elevation); Mercer walked backwards and Follow onto grids failed. Nine passenger seats detected, zero available: all misclassified as protected. No successful boarding/seating established.

## v0.2.7 — Next development candidate (not installed)
Planned corrections: seat classification and separate seat test, closer ramp points, footing and orientation, controlled jump checks, Follow integration, speed/hesitation, simpler menus and actionable failure reasons. No local implementation or live test claimed. Usage limit temporarily delays implementation, per creator.

## Next acceptance checks
1. Isolated passenger-seat classification and actual occupancy, preserving pilot/control seats.
2. Repeat P4 and level entrance, both ship and rover; check facing and safe fallback.
3. Repeat Follow across terrain/grid boundary, then full rally/board/disembark sequence.
4. Repeat cargo transfers, capacity and reload; preserve HUD contrast and diagnostics.
5. Record exact game build and evidence per run. All release gates remain locked.

See #11, #12, #13 and #14. This is a documentation update only.
