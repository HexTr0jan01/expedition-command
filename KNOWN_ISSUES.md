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

## Current vehicle blockers — Playtests 006/007
- #11 Boarding failed in both builds; two seat assignment exceptions in v0.2.5; nine detected passenger seats classified protected in v0.2.6.
- #12 P4 terrain-grid crossing failure (~2.95–2.97 m distance, 0.80 m elevation); backward walking and failed Follow onto grid.
- #13 Cargo persistence and capacity not yet verified.
- #14 Preserve improved contrast; actionable failure reasons and menu simplification pending.
- v0.2.7 is proposed/not installed. See [field report](devlogs/005-vehicle-expeditions.md).
