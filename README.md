<a href="https://afwadh4701.github.io/"><picture>
  <source media="(max-width: 620px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/rover-compact.svg">
  <img src="assets/rover-header.svg" width="100%" alt="Afwadh Vezhapilly Basheer, Robotics and Mechatronics Engineer in Dubai. Concept drawing of my simulated agricultural rover.">
</picture></a>

**[Explore my portfolio](https://afwadh4701.github.io/)** · [View résumé](docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf) · [Download PDF](https://github.com/Afwadh4701/Afwadh4701/raw/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/afwadh/) · [Email](mailto:afwadh@gmail.com)

I’m **Afwadh Vezhapilly Basheer**, a robotics and mechatronics engineer in Dubai. I build mobile robot controllers, track objects with cameras and connect sensors to motors. I completed my MSc in Robotics at Heriot-Watt University Dubai in 2026.

## How a rover handles loose ground

I compared two local planners on simulated farm tracks. **DWA finished sooner in 23 of 24 conditions. TEB stopped closer to the goal in all 24.** The exception on time was the full sand crossing. I also wrote a Python supervisor that adjusts speed and acceleration when the ground disrupts motion.

[Compare the 24 conditions](https://afwadh4701.github.io/#project/rover-navigation) · [ROS and Gazebo code](https://github.com/Afwadh4701/agricultural-robot-navigation-ros) · [Results and figures](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/docs/RESULTS.md)

<details>
<summary>What changed when I slowed the rover down?</summary>

On the diagonal crossing, mean odometry speed fell by 11.7% and the trip took 9.28 seconds longer. Mean risk fell in two of the three supervised runs. I kept route selection with the planner.

[Velocity supervisor](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/scripts/safety_velocity_supervisor.py) · [Measured speeds](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/analysis/figures/supervisor_odom_speed_comparison.png)

</details>

## Vision and embedded control

**[Tracking a moving cup](https://github.com/Afwadh4701/robotic-machine-vision)**  
I used OpenCV and a Kalman filter to reduce jitter by 29.8% in a video replay. The filter overshot when the cup stopped. In a separate stereo experiment I triangulated 3,439 points and measured 0.17 pixels of mean reprojection error.  
[Watch the recording](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/Robot.mp4) · [Compare tracks](https://afwadh4701.github.io/#project/machine-vision)

**[Temperature-controlled fan](https://github.com/Afwadh4701/temperature-controlled-fan-system)**  
I wired a DHT11 sensor and a motor driver to an Arduino Uno. My Embedded C firmware sets the output, and a Python dashboard lets the operator override it.  
[Watch the prototype](https://youtu.be/PRpInFFTKfk) · [Try the temperature rule](https://afwadh4701.github.io/#project/fan-controller) · [Circuit](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/assets/circuit-schematic.png)

**[Image processing in MATLAB](https://github.com/Afwadh4701/matlab-image-processing)**  
I reconstructed a 44-point boundary using ten Fourier coefficients. The root mean square displacement was 0.017 pixels.  
[Compare outlines](https://afwadh4701.github.io/#project/image-processing) · [Boundary code](https://github.com/Afwadh4701/matlab-image-processing/blob/main/transforms/fourier_boundary.m)

## Team projects

- **[Webots e-puck controllers](https://github.com/Afwadh4701/webots-epuck-controllers)** — I worked on the fitness function and sensor inputs for evolutionary control. Our separate rule-based controller returned to the line twice in a [60-second simulation](https://afwadh4701.github.io/#project/webots).
- **[Letter sorting gantry](https://afwadh4701.github.io/#project/letter-sorting)** — I helped integrate the Webots model with MATLAB and Stateflow sequencing. We placed letters within 1.8 mm of the target in simulation. Our case study describes the handoff from conveyor to shelf.
- **[Food classification and calorie prediction](https://github.com/Afwadh4701/food-classification-and-calorie-prediction)** — I compared Random Forest and XGBoost on nutrition labels. Our team also classified 17 food categories. [Compare the results](https://afwadh4701.github.io/#project/food-recognition) or [download the trained networks](https://github.com/Afwadh4701/food-classification-and-calorie-prediction/releases/tag/v1.0.0).

<details>
<summary>My education and internships</summary>

I earned a B.Tech in Robotics and Mechatronics at CHRIST University in Bangalore and spent six months at THWS in Schweinfurt studying machine vision and automation. I went on to study mobile robotics and control in Dubai.

I worked on Python development and machine learning at Strokx Technologies in 2022 and 2023. At Tenzotech, I analysed customer purchases and automated reports from December 2023 to March 2024.

[Experience](https://afwadh4701.github.io/#experience) · [Education](https://afwadh4701.github.io/#education) · [Skills and project examples](https://afwadh4701.github.io/#skills)

</details>

## Contact

For robotics, embedded systems or automation work, [email me](mailto:afwadh@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/afwadh/).

<img src="assets/closing.svg" alt="" width="100%">
