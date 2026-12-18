# Afwadh Vezhapilly Basheer

**Robotics & Mechatronics Engineer** · Dubai, UAE · [LinkedIn](https://www.linkedin.com/in/afwadh/)

I build controllers for mobile robots and embedded devices. I use simulation, sensor recordings and hardware prototypes to test how they respond when conditions change.

## [Agricultural robot navigation](https://github.com/Afwadh4701/agricultural-robot-navigation-ros)

For my MSc Robotics dissertation at Heriot-Watt University Dubai, I compared DWA and TEB on a simulated Jackal driving over soft sand, uneven ground and ruts. **DWA finished faster in 23 of 24 test conditions** on average. **TEB stopped closer to the goal in all 24.**

I wrote a Python supervisor that adjusts the robot’s speed and acceleration limits using odometry and motion feedback. In the diagonal rut crossing, it reduced mean speed by **11.7%** and added **9.3 seconds** to the trip.

[Explore the ROS nodes](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/tree/main/scripts) · [Check the results](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/docs/RESULTS.md)

## [Intelligent Robotics · e-puck controllers](https://github.com/Afwadh4701/webots-epuck-controllers)

Our team tested line following, light seeking and evolutionary control in Webots. I focused on the neural controller’s **fitness function and sensory inputs**. In a separate 60-second recording, the rule-based controller returned to the line twice after following an obstacle’s edge.

[See the controller states](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/docs/line-states.png) · [Read the fitness function](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/evolutionary-control/controllers/epuck_starter/fitness.py)

## [Temperature-controlled fan](https://github.com/Afwadh4701/temperature-controlled-fan-system)

I built an **ATmega328P** fan controller in AVR C and a **Python** desktop dashboard. The board reads temperature and humidity, adjusts motor power with PWM and accepts manual commands over UART. You can try the dashboard without the hardware.

[Watch the prototype](https://youtu.be/PRpInFFTKfk) · [Try the demo](https://github.com/Afwadh4701/temperature-controlled-fan-system#try-the-dashboard-without-a-board) · [Read the firmware](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/firmware/main.c)

## [Image processing in MATLAB](https://github.com/Afwadh4701/matlab-image-processing)

I compared three ways to extract the skeletons of **nine silhouettes**. I also tested how much detail a shape retains when compressed. With just ten Fourier coefficients, I reconstructed a 44-point cross with a root mean square error of **0.017 pixels**.

[See the reconstruction](https://github.com/Afwadh4701/matlab-image-processing/blob/main/descriptor-comparison.png) · [Explore the MATLAB scripts](https://github.com/Afwadh4701/matlab-image-processing/tree/main/transforms)

## Team projects

- **Letter sorting gantry** · I helped model a three-axis gantry in Webots and program its control sequence in MATLAB and Stateflow. Our team placed letters within **1.8 mm** of the target in simulation.
- **Data mining and machine learning** · Our team’s EfficientNetB0 model classified food images across **17 classes with 88.27% accuracy**. Our random forest predicted calories from nutrition data with **R² ≈ 0.98**.

<details>
<summary><strong>Education and experience</strong></summary>

- **MSc Robotics** · Heriot-Watt University Dubai
- **B.Tech Robotics & Mechatronics** · CHRIST University, Bangalore · 9.35/10
- **Exchange programme** · THWS, Schweinfurt, Germany
- **Tenzotech** · Web development and data analysis internship, 2023–2024
- **Strokx Technologies** · Python development internship, 2022, and machine learning internship, 2023

</details>
