# A passenger, a ramp and a tight stairwell

14 December 2026 · [Kiggy Labs](https://expedition-command.hext0jan.chatgpt.site)

## Playtest 009 · 0.2.8

Six recordings and plugin logs documented four different parts of transport.

- Mercer crossed the taught ramp from terrain to deck in 10.55 seconds. This was an Interior order.
- Developer-assisted positioning and seat requests succeeded at S3 and S8. The rover reached 18 km/h with Mercer aboard.
- Two Exit commands and one Follow crossing rejected a descent near P6. The readings were about 0.72–0.75 m. A height limit alone cannot distinguish a continuous ramp from a ledge.
- At the interior staircase the trail cursor stayed at 27.7 m for over 40 seconds. Corner cutting and available clearance remain hypotheses. Exiting S8 also stalled on the approach to the lower deck.

## Local build 0.2.9 · pending in-game tests

The offline checks cover the previous ramp readings against synthetic continuous slopes and abrupt drops, tight turns, aisle records, jump settling and retry bounds. They cannot validate real collisions or game AI.

1. Compare a wide stair, a narrow straight stair and the original corner.
2. Test both directions of the entrance with one recruit on foot.
3. Record an aisle connection. Issue Board, verify the actual passenger seat, drive briefly, park and issue Exit.
4. Repeat with several recruits and check reservations, spacing and the driver’s seat.

A 0.94 m rise was previously reported as no lift. New diagnostics compare physical displacement and settling with movement flags and health samples. A future vault or drop planner would also need headroom, horizontal reach, gravity, a clear landing area and evidence on damage. Automatic shortcuts over railings remain disabled.

Related work includes #11, #12 and #14. The public installer remains gated by #10. No game assets, builds or saves are included in this report.