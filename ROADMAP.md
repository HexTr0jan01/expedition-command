# Expedition Command roadmap

[Field reports](https://expedition-command.hext0jan.chatgpt.site) · [Suggest a vehicle layout](https://github.com/HexTr0jan01/expedition-command/issues/15)

Updated 15 December 2026. The public repository documents development. There is no public installer yet.

## Demonstrated in game through v0.2.11
- [x] Recruit NPCs, issue squad orders and display navigation diagnostics.
- [x] Observe dynamic use of player-built cover and an automatic three-member rejoin. Repeatability still needs testing.
- [x] Record cargo transfer and teach an entrance on a vehicle.
- [x] Walk from terrain to the deck using the Interior order.
- [x] Confirm passenger seating and release in separate developer-assisted tests. Ride in S8 at 18 km/h.

- [x] Playtest 012: one ordinary Board command took Mercer from terrain to S8 in ~61 seconds. Return still requires intervention.

## Playtest 013 · v0.2.12.2 Grid Intelligence (offline-verified, live pending)
- [ ] Link all recruits to rover grid; record ~10 minutes of ordinary Follow across varied surfaces.
- [ ] Compare successful/failed movement evidence against footage; inspect directional and recruit-specific data.
- [ ] Verify shared vehicle-specific heatmap and Journey Map usability, persistence after reload and grid isolation (#27).
- [ ] Retest P4/hinge transitions and ordinary Exit separately. No learned routing yet.

## Earlier unresolved vehicle acceptance checks
- [ ] Compare measured jump height with lift and landing messages.
- [ ] Verify P6 ramp descent and a retry near the failed waypoint (#12).
- [ ] Compare staircase width and corner clearance during single-file Follow (#7, #14).
- [ ] Teach the route from the final entrance point to a seat and verify it in reverse.
- [ ] Complete a full Board, drive, park and Exit cycle without developer placement; boarding alone passed in 012. Repeat with two passengers and check driver protection (#11).
- [ ] Check cargo quantities and persistence after the trip (#13).

## Research · no scheduled release
- Measure headroom, landing support, height and health changes before considering vaults or deliberate drops. A jump in place cannot establish a safe fall distance.
- Explore alternative entrances, interior mapping, jetpack travel and idle crew duties.

## Continuing development priorities
- [ ] Regression-test world creation and loading
- [ ] Improve cover selection, especially exposed squad members
- [ ] Measure sustained movement and arrival distances on the latest installed build
- [ ] Patrols and waypoint orders
- [ ] Intelligent group movement and communication
- [ ] Repeat the three-recruit restart check on the latest installed build
- [ ] Recover missing Playtest 004/005 evidence; compare navigation with the latest field trial
## Release preparation
- [ ] Import and audit source
- [ ] Record exact game and plugin versions
- [ ] Document installation, removal and save backup
- [ ] Closed alpha, then public alpha after owner approval
