<p><img src="./assets/field-robot.png" width="100%" alt="Afwadh Vezhapilly Basheer, Robotics and Mechatronics Engineer in Dubai, UAE. A four-wheeled rover follows a route across uneven terrain."></p>

<p align="center"><a href="https://github.com/Afwadh4701/Afwadh4701/blob/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf"><img src="./assets/links/resume.svg" alt="View résumé (PDF)" width="143"></a> <a href="https://github.com/Afwadh4701/Afwadh4701/raw/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf"><img src="./assets/links/download.svg" alt="Download PDF" width="143"></a> <a href="https://www.linkedin.com/in/afwadh/"><img src="./assets/links/linkedin.svg" alt="Connect on LinkedIn" width="143"></a> <a href="https://youtu.be/PRpInFFTKfk"><img src="./assets/links/demo.svg" alt="Watch the fan prototype" width="143"></a></p>

I earned my **MSc in Robotics** from **Heriot-Watt University Dubai** in **2026**. For my dissertation, I built a speed controller for a simulated rover crossing soft sand and wheel ruts.

## Selected projects

<p>
<a href="https://github.com/Afwadh4701/agricultural-robot-navigation-ros">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/projects/navigation-mobile.svg">
    <img width="100%" src="./assets/projects/navigation.svg" alt="Agricultural robot navigation. DWA was faster on average in 23 of 24 test conditions. TEB stopped closer to the goal in all 24.">
  </picture>
</a>
</p>

<p>
<a href="https://github.com/Afwadh4701/robotic-machine-vision">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/projects/stereo-mobile.svg">
    <img width="100%" src="./assets/projects/stereo.svg" alt="Machine vision for robotics. I reconstructed 3,439 points from two camera views. The mean reprojection error was 0.17 pixels.">
  </picture>
</a>
</p>

<p>
<a href="https://github.com/Afwadh4701/webots-epuck-controllers">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/projects/controllers-mobile.svg">
    <img width="100%" src="./assets/projects/controllers.svg" alt="Evolving an e-puck controller. I expanded the robot’s sensor inputs and designed a fitness function that rewards progress and discourages spinning.">
  </picture>
</a>
</p>

<p>
<a href="https://github.com/Afwadh4701/temperature-controlled-fan-system">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/projects/fan-mobile.svg">
    <img width="100%" src="./assets/projects/fan.svg" alt="Temperature-controlled fan. I built a fan that adjusts its speed as the room warms up. A desktop dashboard lets you take over manually.">
  </picture>
</a>
</p>

<p>
<a href="https://github.com/Afwadh4701/matlab-image-processing">
  <picture>
    <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/projects/fourier-mobile.svg">
    <img width="100%" src="./assets/projects/fourier.svg" alt="Shape reconstruction in MATLAB. I used 10 Fourier coefficients to recover a 44-point outline. The root mean square displacement was 0.017 pixels.">
  </picture>
</a>
</p>

<details>
<summary><strong>Explore the code, plots and demos</strong></summary>

- **[Agricultural robot navigation](https://github.com/Afwadh4701/agricultural-robot-navigation-ros)** · On a diagonal rut crossing, my [speed controller](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/scripts/safety_velocity_supervisor.py) reduced mean speed by **11.7%** and added **9.3 seconds** to the trip. [Compare the planners](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/docs/RESULTS.md) or [browse the ROS nodes](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/tree/main/scripts).
- **[Machine vision](https://github.com/Afwadh4701/robotic-machine-vision)** · I tracked a moving cup with a Kalman filter. The [trajectory plot](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/trajectory.png) shows where the estimate overshot the cup as it stopped. Explore the [Python demos](https://github.com/Afwadh4701/robotic-machine-vision/tree/main/python) and [MATLAB experiments](https://github.com/Afwadh4701/robotic-machine-vision/tree/main/matlab).
- **[Webots controllers](https://github.com/Afwadh4701/webots-epuck-controllers)** · See how the [fitness function](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/evolutionary-control/controllers/epuck_starter/fitness.py) scores turns and how our [rule-based controller](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/docs/line-states.png) found the line twice after following an obstacle’s edge.
- **[Temperature-controlled fan](https://github.com/Afwadh4701/temperature-controlled-fan-system)** · [Try the dashboard without a board](https://github.com/Afwadh4701/temperature-controlled-fan-system#try-the-dashboard-without-a-board), inspect the [circuit](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/assets/circuit-schematic.png) or read the [AVR firmware](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/firmware/main.c).
- **[Image processing](https://github.com/Afwadh4701/matlab-image-processing)** · [Compare the reconstructed outlines](https://github.com/Afwadh4701/matlab-image-processing/blob/main/descriptor-comparison.png), [run the Fourier example](https://github.com/Afwadh4701/matlab-image-processing/blob/main/transforms/fourier_boundary.m) or explore [three skeleton extraction methods](https://github.com/Afwadh4701/matlab-image-processing/tree/main/skeletons) across nine silhouettes.

</details>

## Team projects

- **Robotic letter sorting** · I helped model a three-axis gantry in Webots and program its motion in MATLAB and Stateflow. Our team placed letters within **1.8 mm** of their target in simulation.
- **Food recognition and calorie prediction** · Our team’s EfficientNetB0 model classified **17 food categories** with **88.27% accuracy**. We also used a random forest to predict calories from nutrition data, achieving **R² ≈ 0.98**.

<details>
<summary><strong>Education and internships</strong></summary>

- **MSc Robotics** · Heriot-Watt University Dubai · 2025–2026, completed
- **B.Tech Robotics and Mechatronics** · CHRIST University, Bangalore · 2020–2024 · GPA 9.35/10
- **Exchange programme** · THWS, Schweinfurt, Germany · Machine vision, industrial robotics and automation
- **Tenzotech** · Web development and data analysis intern · 2023–2024
- **Strokx Technologies** · Machine learning intern in 2023 and Python development intern in 2022

</details>

[View my résumé](https://github.com/Afwadh4701/Afwadh4701/blob/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf) · [Download the PDF](https://github.com/Afwadh4701/Afwadh4701/raw/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/afwadh/)
