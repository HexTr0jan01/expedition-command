# Changelog

## Planned v0.2.7 · 13 December 2026
- Correct passenger-seat classification; isolate seating test.
- Improve ramp sampling, footing, facing, jump validation and Follow integration.
- Refine movement speed/hesitation, menus and failure diagnostics.
- Not implemented locally or live-tested; no release claimed.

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
