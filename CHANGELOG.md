# Changelog

## v0.2.12.2 · 15 December 2026 · Pathfinder — Grid Intelligence
- Reported built and verified offline: persistent vehicle-specific shared heatmap, directional/recruit evidence and interactive Journey Map.
- Observational only; no learned route selection or autonomous exploration claimed.
- Playtest 013 pending. v0.2.12 also reported built and checked offline; exact intermediate changes not re-inspected.

## v0.2.11 · Playtest 012
- Ordinary Board command brought Mercer from terrain to S8 in ~61 seconds. Repeated seating and route recovery observed; health preserved.
- Return required intervention; P4/hinge transitions remain unresolved.

## v0.2.10 · Playtest 011
- Reported built and checked offline. Mercer reached S8 on a 55-point route in 48 seconds; ascent passed, descent failed at 60 cm ramp / 40 cm stairs transitions.

## v0.2.9 · Playtest 010
- Four 0.94 m jumps, 80% health reported. Partial ramp ascent; P6 descent, stairs, route teaching and seating failed. 25 overlay exceptions; recordings 6–8 not reviewed.

## v0.2.8 · Playtest 009
- Taught terrain-to-deck entrance and separate developer-assisted seating/release and passenger travel at 18 km/h observed.

[Field report](devlogs/007-grid-intelligence.md) · [Earlier report](devlogs/006-interior-navigation.md). No public binary.


## v0.2.7 (historical proposal; exact implementation record unavailable) · 13 December 2026
- Correct passenger-seat classification; isolate seating test.
- Improve ramp sampling, footing, facing, jump validation and Follow integration.
- Refine movement speed/hesitation, menus and failure diagnostics.
- Status at time of proposal; later builds supersede this entry. No release claimed.

## v0.2.6 · 13 December 2026
- Reported terrain-grid crossing, controlled jumps, seat fix, sequential boarding, disembark recovery, entrance locks and diagnostics.
- High-contrast navy/gold/off-white/coral HUD approved by creator.
- Playtest 007: route visualization, entrance lock and exterior rally passed; P4 crossing, Follow onto grid and seating failed (9 detected, 0 available).

## v0.2.5 · 13 December 2026
- Reported vehicle-relative routes, taught entrances, seat reservations, cargo distribution and HUD redesign.
- Playtest 006: registration, recorded routes, rally and rejoining passed; boarding failed with two seat-assignment exceptions. 202 cargo units recorded across Finch and Mercer.

## v0.2.4 · 12 December 2026
- Threadline + Cargo: route following and initial inventory transfer support; Operation Trailblazer prepared for organic survival testing.
- Exact Playtest 004/005 outcomes not recovered; capacity and persistence require repeatable verification.

[Detailed field report](devlogs/005-vehicle-expeditions.md). Versions are reported local development builds, not GitHub releases.

## v0.2.3 · 12 December 2026 · Project Breadcrumb
- Added Auto, Trail and Direct follow modes, individual trail progress and 2 m single-file targets.
- Added trail markers, history reset, timed trials and local log comparison in the Field Guide.
- Offline verification passed. [Playtest 004](devlogs/004-breadcrumb.md) is pending.

## v0.2.2 · 12 December 2026 · Terrain & Awareness
- Added bounded detour checks, nearby alternative marks, cover rechecks and a minimum native AI handoff interval.
- Hid inactive destinations during suspension and handoff. Limited Follow refreshes.
- Playtest 003 ended with 3/3 in formation, with 21 stalls during the recording. Navigation remains open under #7.

## v0.2.1 · 12 December 2026 · Private local candidate
- Added pass-through travel, shorter retries, sprint catch-up and patrol regrouping.
- Added automatic native AI handoff during travel and resumption after six quiet seconds.
- Added aim correction, measured Move range, intermediate route markers and retry logging.
- Offline checks passed. Live performance, cover behaviour and supported distances remain unverified.

## Project setup
- Established private Kiggy Labs project documentation (12 December 2026).
- Retrospective gameplay observations recorded in devlogs/001-foundation.md.
- Existing plugin version history and build identifiers pending source import. No new gameplay changes claimed by this documentation commit.
