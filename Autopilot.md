# Autopilot System

[<-Table of Contents](https://github.com/d7KrEoL/avionics/tree/main/Readme/Wiki/WIKI.md)

> [!NOTE]
> This section can be expanded. Share your observations on the [Discord server](https://discord.gg/QSKkNhZrTh) of the script.

#### The autopilot in the avionics script is designed to fly to the current waypoint along a straight-line trajectory, at the maximum speed possible for this purpose.

## Autopilot Operation Principles and Technical Specifications (TTS):
- Flies to the waypoint along the shortest trajectory, if there is no need to avoid obstacles;
- When obstacles are detected, it tries to avoid them autonomously;
- The cruise altitude is taken from the waypoint's altitude. If the waypoint is close to the ground level, the autopilot will fly the aircraft at the minimum safe altitude, taking obstacles into account;
- Flight is conducted at maximum engine power, with afterburner manually controlled by the pilot (enabled or disabled);
- Upon reaching a waypoint, the autopilot automatically switches to the next waypoint in sequence. If there are no more waypoints, it returns to the first waypoint;
- If the waypoint cannot be reached due to obstacles or other reasons, the aircraft will circle above the current waypoint until the pilot manually changes it (using the [ or ] keys);
- To disable the autopilot in normal conditions, use the command `/swapto`;
- To disable the autopilot in an emergency, simply take control of the aircraft.

> [!WARNING]
> Autopilot is not a perfect system, errors may occur under certain conditions. The pilot must always monitor the situation in the air regardless of the flight mode!

## Key Information
|         Parameter               |             Specification              |
|----------------------------------|----------------------------------------|
| Aircraft Support                 | Yes                                    |
| Helicopter Support               | Yes                                    |
| Maximum Speed                    | Corresponds to the maximum speed for the type of aircraft |
| Obstacle Avoidance               | Yes, under ideal conditions            |
| Climb Profile                    | (initial altitude)_/````````````(WPT) - climb in the shortest time, then flight at the altitude indicated in the waypoint |
| Collision Warning System         | Not available                          |
| Target Intercept Autopilot       | Not available                          |
| Threat Warning System            | Flares drop, automatic ejection - if enabled in settings |
| Automatic Takeoff System         | Not available (! do not activate autopilot on the ground!) |
| Automatic Landing System         | Not available (deactivate autopilot before entering the glide slope) |

Autopilot is activated **only in navigation mode**, using the command `/swapt`. To deactivate autopilot, you can use the command `/swapto` or press any control key for the aircraft (````W```` ````A```` ````S```` ````D```` ````Q```` ````E```` and arrow keys).
