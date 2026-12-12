# 003 · Continuous travel
12 December 2026 · Private playtest · #3, #5, #6, #7

## What happened on v0.2.0
After a full game restart, three recruits returned automatically with matching saved identities, teams and callsigns. A nearby Move took 5.87–6.47 seconds across the squad. The intended distance was about 50 m and was not measured. At roughly 200 m, recruits advanced in bursts on Follow. The tester clarified that distant Move also progressed in bursts. The log shows repeated route recovery and separate aim misses. The cause and practical maximum range remain open.

## What changed locally
The 0.2.1 candidate uses 32 m intermediate legs beyond 42 m, early handoff and shorter retries. It checks actual movement during detours and preserves inactivity timing on target refresh. Follow requests a sprint beyond 28 m from the formation slot and exits catch-up inside 12 m. Patrol stragglers can regroup. Native AI can take over on contact during travel and return after six quiet seconds. Cover choice and movement during contact remain engine-controlled.

## Verification
Built for Steam 4.1.1.97. The extracted source passed offline route arithmetic, recovery thresholds, 2,048 formation layouts, profile round-trip, binding and standby checks. No live result yet.

- ZIP SHA-256 `9C86496E25E49387C7DAC174BED85FB17716CE11CBCFF7A1DAE84D305FC737FA`
- DLL SHA-256 `5C44B3FA9299DB1A4F6E1A828E9BB8515CDB2160C063B15268B344C7ABFF7E2B`

## Next field run
Enable developer view. Compare nearby Move with a measured 150–200 m Move and Follow on the same terrain. Record aim correction, pauses, leg requests, retries and arrival of each member. Test cancellation, patrol regrouping and restoration after contact separately. Keep release gates open.
