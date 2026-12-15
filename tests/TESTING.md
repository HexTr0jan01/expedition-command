# Testing protocol
Use a disposable world or backed-up save. Record date, game build, plugin commit, world type, hardware, reproduction steps, expected/actual result, pass/fail and evidence.

| ID | Scenario | Expected result | Evidence status |
|---|---|---|---|
| T01 | Create and reload world | No loading failure | Later success reported; repeat required |
| T02 | Recruit NPCs | Friendly squad responds to commands | Reported |
| T03 | Reload with NPCs | NPCs survive; verify membership separately | 3/3 identities restored automatically on v0.2.0 full restart |
| T04 | Use lander as cover | Units seek suitable positions | Reported; possible exposed unit |
| T05 | Enable developer overlay | Markers and routes align with world | Reported |
| T06 | Issue distant orders | Document maximum range and latency | Intermittent travel on v0.2.0 · [retest](../devlogs/003-continuous-travel.md) |
| T07 | Patrol and group coordination | Follow waypoints without collisions | Repeat on v0.2.3 |
| T08 | Remove plugin and reload copy | Document removal behaviour | Not tested |
| T09 | Wreck traversal | All three exit and regroup. Record stalls and detours | v0.2.2 partial, 21 stalls and 13 detours |
| T10 | Auto, Trail and Direct | Compare equivalent runs with Service 6 | [Playtest 004 pending](../devlogs/004-breadcrumb.md) |
| T11 | Trail breaks | No airborne bridge, resume on ground, Hold clears target | Pending |

| T12 | Passenger classification / isolated seating | Eligible passenger seat reserved and occupied; control seats protected | v0.2.6 failed: 9 detected / 0 available; #11 |
| T13 | Terrain-grid crossing / ramp / level entry | Reach entrance, face travel direction, no stall; repeat Follow | v0.2.6 failed at P4; #12 |
| T14 | Vehicle integration | Register, teach entrance, rally, board, travel, disembark, regroup | Ordinary terrain-to-S8 Board passed in 012 (~61 s); exit/return incomplete |
| T15 | Cargo | Transfer quantities correct, capacity respected, persist across reload | 202 units reported in 006; capacity/reload pending; #13 |
| T16 | HUD readability and diagnostics | Retain approved contrast; clear actionable failure reasons | Palette approved in 007; diagnostics/menu changes pending; #14 |

Do not carry forward pass results between versions without explicit re-verification. Latest candidate v0.2.12.2 requires in-game verification.

| T17 | Grid Intelligence Follow session | ~10 min on rover, all available recruits linked; compare successes/failures and direction/recruit evidence to recording | Pending Playtest 013; #27 |
| T18 | Journey Map persistence / isolation | Shared per-grid observations survive save/reload and do not leak to another grid | Pending #27 |
| T19 | Return / hinge regression | Ordinary Exit and regroup without intervention; record P4/hinge failures | Playtest 012 return required intervention |
| T20 | Overlay regression | No repeated diagnostic exceptions; record count and duration | 25 exceptions in 010; latest unverified |

Repeat scenarios against exact build before release. Never treat subjective performance as a measured benchmark.
