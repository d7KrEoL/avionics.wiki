# Close Air Combat (CAC) Mode

[<-Table of Contents](https://github.com/d7KrEoL/avionics/blob/main/Readme/Wiki/WIKI.md)

Intended for aerial combat in conditions of visual contact with the enemy. In versions prior to 0.1.3, this mode automatically combines with the navigation mode.

> [!NOTE]
> Target acquisition in close range is only available in CAC mode.

In this mode, the helmet-mounted targeting system is activated, allowing the aircraft's onboard system to lock onto the nearest air target in the center of the visibility zone (center of the screen). To disengage from the current target, press the Backspace key.
Once the target is locked, the onboard system will track the target aircraft's parameters and display them to the pilot.
The target lock will be released if the reset hotkey (Backspace) is pressed, if the target is obstructed by an obstacle preventing the aircraft radar from detecting it, or if the enemy aircraft flies out of the vehicle render zone.
After the lock is released, the target can be re-acquired once it returns to the visibility zone.

#### Target information is displayed (fig. 4-6):
- On the ILS, near the main flight parameters (above speed, above and below course, above flight altitude in the ISA system).
- On the target information block.
- Directly next to the target on the screen.
- At points corresponding to the end of the velocity vector and the longitudinal axis vector.
- On the mini-map (radar), as text indicators (Aircraft name [Altitude], -[v]- for velocity vector, -[w]- for longitudinal axis vector).
![VFR01](https://github.com/d7KrEoL/avionics/blob/ffbd5a962e53a9403fccf94452e98aed58ea1867/Readme/4.%20%D0%91%D0%92%D0%91%20-%20%D0%BE%D0%B1%D0%B1%D0%B0%D1%8F%20%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D1%8F.png)

![VFR02](https://github.com/d7KrEoL/avionics/blob/ffbd5a962e53a9403fccf94452e98aed58ea1867/Readme/5.%20%D0%91%D0%92%D0%91%20-%20%D0%BF%D0%BE%D0%B4%D1%80%D0%BE%D0%B1%D0%BD%D0%B0%D1%8F%20%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D1%8F.png)

![VFR03](https://github.com/d7KrEoL/avionics/blob/ffbd5a962e53a9403fccf94452e98aed58ea1867/Readme/6.%20%D0%91%D0%92%D0%91%20-%20%D0%A0%D0%B0%D0%B4%D0%B0%D1%80%20(%D0%BC%D0%B8%D0%BD%D0%B8-%D0%BA%D0%B0%D1%80%D1%82%D0%B0).png)

#### To lock onto a target:
1. Switch to CAC mode (in version 0.1.2, this mode is active by default);
2. Aim the camera so that the aircraft of interest is as close to the center of the screen as possible;
3. Verify that the correct target is locked. If the wrong target is locked (which can be tracked via the radar in low visibility), adjust the camera so that the desired aircraft is nearest to the center of the screen and reset the lock using the Backspace key.
4. Repeat the procedure outlined in step 3 to lock onto a new target.
![avionics_targetingLow](https://github.com/d7KrEoL/avionics/assets/74565655/95c82189-fa05-4cc5-acfd-04d5aca97a28)

> [!WARNING]
> If after switching modes, the ILS grid remains in CAC mode, switch back to the desired mode using the command `/swamode 1`, reset the target using the reset hotkey (default Backspace), and then switch to the desired operating mode.

### Intercepting Targets:
1. Begin a turn towards the target and direct the camera to where the target aircraft is likely to be, so the onboard targeting system can lock onto the intercepting aircraft.
2. Use the mini-map or visual cues to take a course towards the target's velocity vector -[v]-, or the longitudinal vector -[w]-.
3. Maintain speed and altitude greater than the target's if the target is fast, and lower altitude if not.
4. As you approach the target, avoid flying past it, so adjust altitude and speed in advance to match the necessary parameters for the task at hand.

![Avionics_InterceptLow](https://github.com/d7KrEoL/avionics/assets/74565655/b9039ada-8be0-499e-99a4-50fe71c79856)