#4 Autonomous System on Mars 
Part 1: Problem Analysis.
What is a dust storm on Mars?
-on Mars these storm dust appear, they can be regional or can affect the whole planet.
-composition: the dust particles are extremely small, aprox 1-2 μm (its similar in texture to talcum powder)
-it appear because the solar radiation is heating the surface of the planet, that is heating the thin atmosphere, and it creates powerful upward air currents that lift the dust to extreme altitude.
-because of the triboelectric charging, appear electrical discharges , not really like lightnings, because the thin atmosphere.

How does it affect us?
Problems that can appear because of the texture of the dust:
-Sensor degradation and failure -> the thin dust can block the visible specter, ultrasonic sensors can detect obstacles that are not there. 
     Q1:What kind of sensors can we use, or how can we use them so that the dust wont affect our data?
-Structural integrity-> the particle of dust can get in the mobile parts of the aircraft.
      Q2: Are the actuators and the air cooling intakes sufficiently sealed against 1-2 μm particles? 
-Energy intake
       Q3: If the aircraft is solar powered, how long does the battery last, especially in an environment that could use more power because of the harsh condition (wind-the actuators need more power to stabilize the aircraft)
-Navigation in featureless environments -> dust reduces visibility to near zero.
       Q4: In "zero-visibility" conditions, how can the autonomous system confirm its position and altitude to avoid crashing into terrain features that are no longer visible?
-Aerodynamics and Stability: the dust storm also changes the medium in which the aircraft flies. 
         Q5: What kind of control systems are already on the aircraft, and how would they react if nothing is changed about them?






Part 2 : Proposed Solution
This proposed solution is based on the concept of fault tolerant control, because the communication with Earth has a 14 minutes round trip, and the aircraft detected that the dust storm is 12 minutes ahead. The aircraft will have to be completely autonomous and will have to calculate on its own the commands.
The solution is structured on two operating modes:
       -Nominal operating mode -> used in normal conditions, here the priority is the precision of navigation and energy conservation. The system uses an idealized mathematic model and a control law based on a PID or LQR algorithm tuned for maximum efficiency.
      -Contingency operating mode -> is automatically activated when the storm is detected, here the system is prioritizing survival, it switches to a redundant hardware configuration and a robust control model that is capable to manage the aerodynamic uncertainty that the wind and the dust creates.
I choose this method because of three critical reasons:
-By implementing a dual mode architecture, we achieve a clear decoupling of performance and robustness. This allows the nominal controller to be optimized for efficiency without being constrained by the extreme stability margins required during the storm.
- By defining a threshold-based trigger (atmospheric opacity) the aircraft behavior becomes deterministic. Even in the absence of communication, the team on earth can deduct the intern state of the aircraft and the operating mode that is active based on the last information about the environment.
- The nominal operating mode uses a minimal set of sensors and algorithms, the switch to the contingency mode allows the selective activation of the redundant hardware systems and  increased computational power only when the situation demands it.

Nominal operating mode
1.Hardware configuration.
Navigation: Dual-Camera System -> estimates the velocity and relative position by analyzing the landmarks on the ground.
Altitude: LiDAR Sensors -> measures the distance between the aircraft and the ground, using laser.
Orientation: Primary MEMS IMU -> monitors 3-axis orientation (Pitch, Roll, Yaw).
Energy: Multi-Junction Solar Arrays -> generating the necessary energy and charging the batteries.
2. Software
In the nominal operating mode, the system operates using a linearized plant model, which simplifies the drone's complex dynamics into a set of linear equations for faster processing. The nominal control law is based on PID algorithm tuned for a soft response, and minimizes the steady state-error. Since visual tracking data is highly accurate in normal conditions, the system implements a lightweight processing filter, such as a Complementary Filter.

Contingency operating mode
1.Hardware:
Once the threshold-based trigger for atmospheric opacity is reached, the system deactivates the optical sensors and initializes a specialized sensor suite designed for the low-visibility operation.
Primary navigation: Dopler Radar Altimeter -> emits radio waves to measure altitude and relative velocity.
Attitude estimation: Triple Redundant MEMS IMUs -> they work in parallel for monitoring the stability.
Back-up Power: High-Capacity Battery Reserve 
2. Software:
Once the system is entering the contingency operating mode, it executes a control law switch. The coefficients of the PID, are swapped with a set of high gain values for a more aggressive tuning, this is allowing the aircraft to react instantly to wind gusts. The priority is disturbance rejection, forcing the aircraft to maintain its attitude regardless of environmental turbulence. Since the visual tracking is disabled, the system is going to need to process the data in a more complex way, using extended Kalman filter that can estimate and predict the state of the aircraft more accurately. The filter is programmed to ignore the data that seems impossible. The data from the three IMUs is constantly compared, so that if a sensor is reporting aberrations it can be ignored.
To prevent mode oscillations the system will only return to the nominal mode if the opacity remains below the threshold for a period of time.
