# Targeting Container

[<-Table of Contents](Home)

#### Designed for searching and locking on targets in a combat environment.

## Explanation of Indicators
### Visual Mode
![alt text](https://github.com/d7KrEoL/avionics/blob/1fe9f2973ce6b7dfaadeb9f3fbc30cad482b9537/Readme/2.%20%D0%98%D0%BD%D0%B4%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F%20-%20%D1%80%D0%B5%D0%B6%D0%B8%D0%BC%20%D0%BA%D0%B0%D0%BC%D0%B5%D1%80%D1%8B.png)
### Infrared Mode
![alt text](https://github.com/d7KrEoL/avionics/blob/1fe9f2973ce6b7dfaadeb9f3fbc30cad482b9537/Readme/3.%20%D0%98%D0%BD%D0%B4%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F%20-%20%D0%B8%D0%BD%D1%84%D1%80%D0%B0%D0%BA%D1%80%D0%B0%D1%81%D0%BD%D1%8B%D0%B9%20%D1%80%D0%B5%D0%B6%D0%B8%D0%BC%20%D0%BA%D0%B0%D0%BC%D0%B5%D1%80%D1%8B.png)

## Operating Principles and Technical Specifications of the Targeting Container /swcam:
### Tactical and Technical Specifications
- Maximum horizontal rotation angles: -90/+90 degrees;
- Maximum vertical rotation angles: -90/0 degrees;
- Maximum camera zoom: 60 units;
- Camera can operate in both visual and infrared channels;
- Target locking can be done either visually or based on specified coordinates (waypoints).

### Operating Principle
1. Initially, the aircraft is in piloting mode (standard camera, standard ILS indicators);
2. To switch to the viewing mode and back, enter the command `/swcam` in the chat;
3. When switching from piloting mode to viewing mode, the camera will move to the bottom of the aircraft, and the indicators will change;
4. To rotate the camera on all axes, use the mouse; to zoom in or out, use the mouse wheel;
5. To toggle between the visual and infrared camera channels, use the right mouse button (RMB);
6. To lock the camera on a surface point that the crosshair is currently pointing at, use the left mouse button (LMB);
7. To lock the camera to the coordinates of the current waypoint, use the command `/ppmcam`;
8. To save the manually locked point as a waypoint, use the command `/tarppm`;
9. To unlock the camera, simply press LMB again;
10. To forcibly unlock the point when the regular method is not working, you can use the middle mouse button (press the mouse wheel).
   
![IR Mode LowestSize](https://github.com/d7KrEoL/avionics/assets/74565655/83547e6b-1ba8-4a4e-8812-2b4fecab5497)
