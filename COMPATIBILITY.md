# Compatibility

| Prototype | Local target | Evidence |
|---|---|---|
| 0.2.0 | Space Engineers 2 Steam 4.1.1.97, Windows solo | Recruitment, restart, overlay and nearby Move observed |
| 0.2.1 | Same target, .NET 9 runtime | Long-distance movement and automatic handoff observed. Stalls persisted |
| 0.2.2 | Same target | Wreck run completed with 3/3 back in formation. Repeated stalls |
| 0.2.3 | Steam 4.1.1.97, Windows solo, .NET 9 | Packaged DLL verified offline. Live test pending |

| 0.2.4 | Local SE2 survival trial; exact build not re-confirmed | Threadline + Cargo; complete playtest evidence unavailable |
| 0.2.5 | Local SE2 trial; exact build not re-confirmed | Registration/rally/cargo observations; boarding failed |
| 0.2.6 | Local SE2 trial; exact build not re-confirmed | HUD approved, routes/entrance lock/rally passed; crossing and seating failed |
| 0.2.7 | Not installed or tested | Pending implementation |

Private launch.cmd package. Rebuild with .NET SDK 9 or newer plus the .NET 9 runtime and installed game assemblies. Test on a backed-up world. Saved ownership and profile data can persist after disabling the plugin. No multiplayer or cross-version support established.
