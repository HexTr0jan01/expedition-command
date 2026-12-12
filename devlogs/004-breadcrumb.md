# 004 · Project Breadcrumb
12 December 2026 · Private development · #3, #4, #5, #7, #9

## Why the squad needs a trail

Playtest 002 on v0.2.1 showed all three recruits returning to orders after native AI took over during contact. Long-distance movement improved, but brief stalls continued. One long-distance run logged 430 accepted requests. Acceptance alone cannot establish that a recruit arrived.

In Playtest 003 (Operation Labyrinth, v0.2.2), the squad followed a player through a damaged wreck in Column with 2 m spacing. At 00:48, Mercer and Vega were within 2 m inside the wreck. At 01:55 Mercer was still about 34 m away. At 02:26 all three displayed In formation. The recording does not establish that each recruit took the same doorway.

| Recruit | Accepted requests | Stall events | Detours | Final gap | Health |
|---|---:|---:|---:|---:|---:|
| Mercer | 46 | 9 | 5 | 4 m | 71% |
| Vega | 49 | 5 | 4 | 6 m | 94% |
| Finch | 66 | 7 | 4 | 7 m | 100% |
| Total | 161 | 21 | 13 | | |

The 146-second recording showed no further health loss. Another 24 stalls appeared after recording stopped. They are excluded from the table. The player moved during the test, so closing distance alone cannot prove successful pathfinding.

## v0.2.3 · Private candidate

Follow can now remember up to 128 points on walkable ground. Each follower tracks a separate position along the trail. The squad targets 2 m intervals in single file. Auto switches at bends, on slopes and during recovery. Trail prioritises the recorded route. Direct uses the previous formation logic. A purple line shows the latest 32 segments and B marks a trail target.

Jetpack use, sitting and unsupported ground interrupt the route. Short jumps may still be sampled. Stalled followers can temporarily try Direct. No doorway clearance guarantee or persistent location memory.

Offline checks passed against Steam 4.1.1.97, including 2,048 formation layouts, route crossings, deck separation, history limits and four slots. The private package has not yet passed an in-game trial.

## Playtest 004 · Pending

1. Load a copy of the same world. Verify all three identities, choose All, issue Follow on Orders with keypad 2 and enable diagnostics with *.
2. Cycle / to Service. Use 4 to choose Trail. Walk into the approach so a trail has formed. Use 5 only to reset history between runs.
3. Press 6 at the entrance and again after the last recruit exits. Record any timeout or missing recruit. Repeat with Direct and Auto using the same team, pace, turns and stopping point.
4. Compare completed trials in the local Field Guide. Record arrivals, time, stalls per minute, retries, trail entries and any wrong-deck targets. Keep incomplete runs separate. A lower stall rate alone is insufficient.
5. Separately test jetpack interruption, resuming on landing, and Hold cancelling movement. Check that no old marker reappears.

## Local package identification

- ZIP SHA-256 `B753CA038E937DF9E64CFB838628F19AD0A687C4E835C01B44945913312D0E15`
- DLL SHA-256 `DC6D18515A0FDD2FA031ADB12F807DB145E4EE07A512D6195B43AD30A82728F9`

Source and binaries remain local pending #1. Public release remains gated by #10.
