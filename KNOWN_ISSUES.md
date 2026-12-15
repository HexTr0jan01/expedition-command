# Known issues
- Historical world creation/loading failure: later successful test reported; regression status unverified.
- EC-001 (#7) Repeated blocked reports, initially observed on the rear recruit.
- EC-002 (#7) Follow progressed in bursts at roughly 200 m.
- EC-003 (#5) Some distant aim attempts returned no valid surface.
- EC-004 (#5) Accepted distant Move orders advanced intermittently. No fixed 50 m or 120 m cutoff established.
- EC-001 through EC-004 remain open. See [travel report](devlogs/003-continuous-travel.md).
- EC-009 (#7) Wreck navigation stalls despite accepted requests. [Playtest 003 evidence and 004 plan](devlogs/004-breadcrumb.md).
- EC-010 (#7) Early return from native AI needs a repeat test after timing changes.
- EC-011 (#4) Verify actual shelter at arrival and after a lost cover check.
- EC-012 (#4) Verify stale destination labels clear during suspension, Hold and handoff.
- Breadcrumb limitations include brief jumps sampled near the ground and decks with no confirmed walkable surface.
- One squad member may remain exposed during cover selection; reproduction pending.
- v0.2.0 restored all three members on restart. Repeat after upgrading.
- Game/API compatibility and performance limits unknown.

## Historical vehicle blockers — Playtests 006/007
- #11 Boarding failed in both builds; two seat assignment exceptions in v0.2.5; nine detected passenger seats classified protected in v0.2.6.
- #12 P4 terrain-grid crossing failure (~2.95–2.97 m distance, 0.80 m elevation); backward walking and failed Follow onto grid.
- #13 Cargo persistence and capacity not yet verified.
- #14 Preserve improved contrast; actionable failure reasons and menu simplification pending.
- v0.2.7 was proposed at the time of this report; superseded.  See [field report](devlogs/005-vehicle-expeditions.md).

## Current blockers — through Playtest 012
- #11 Ordinary boarding demonstrated once (~61 seconds to S8); full exit/return and multi-passenger regression still open.
- #12 Return required intervention; P4 and hinge transitions unresolved. Earlier P6 descent and stair failures remain useful regression cases.
- #14 Playtest 010 recorded 25 overlay exceptions; repeat on latest build.
- #27 Grid Intelligence v0.2.12.2 offline verification reported only; persistence, directional/recruit evidence and grid isolation need gameplay validation. No learned routing yet.
