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
| T07 | Patrol and group coordination | Follow waypoints without collisions | v0.2.1 live test pending |
| T08 | Remove plugin and reload copy | Document removal behaviour | Not tested |

Repeat scenarios against exact build before release. Never treat subjective performance as a measured benchmark.
