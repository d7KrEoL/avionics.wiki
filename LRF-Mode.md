# Long-Range Air Combat Mode

[<-Table of Contents](https://github.com/d7KrEoL/avionics/tree/main/Readme/Wiki/WIKI.md)

This mode is intended for conducting long-range air combat. In the context of SAMP, this type of air combat is only possible on the SAMP WARS server or other servers that implement long-range target detection via radar.

> [!WARNING]
> This mode is directly dependent on the information transmitted by the server to the player. Server administrators may disable the transmission of markers for players whose locations you should not know. Therefore, this feature cannot be considered a cheat by definition.

For all servers except SAMP WARS:

When receiving target information (player markers) from the server, the onboard system will automatically render targets within a range of 400 to 1000 meters. Targets closer than this cannot be seen in this mode. For closer-range combat, use the specialized modes (BVB/ZML).

To display targets in Long-Range Air Combat mode, follow these steps:
1. Switch to Long-Range Air Combat mode using the command `/swam 3` or via the `/swavionics` menu.
2. Target markers will be displayed with a standard diamond shape in bright green, showing the distance to the target beneath the marker.

For SAMP WARS:

The target will be locked on. As the distance to the visible detection zone decreases, the aircraft will automatically switch to Close-Range Air Combat mode. If the camera is pointed toward the target, the aircraft will automatically lock onto the target in close combat mode.

To capture a target:
1. Switch to Long-Range Air Combat mode using the command `/swam 3` or via the `/swavionics` menu.
2. AFTER switching to Long-Range Air Combat mode, lock onto the target by pressing the "X" (or "Ч") key.
3. To cancel the lock, press the "X" (or "Ч") key again to remove the server's lock on the target.
4. After closing the distance, if the target is successfully hit, re-enable Long-Range Air Combat mode with the command `/swam 3`.
