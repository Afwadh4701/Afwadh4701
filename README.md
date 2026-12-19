<img src="./assets/field-robot.png" width="100%" alt="Afwadh Vezhapilly Basheer, Robotics and Mechatronics Engineer in Dubai, UAE. A four-wheeled rover follows a route across uneven terrain.">

I build **navigation, vision and control systems** for robots. For my MSc Robotics dissertation at Heriot-Watt University Dubai, I tested how a rover should adjust its speed on sand and rutted ground.

[Connect on LinkedIn](https://www.linkedin.com/in/afwadh/) · [Watch my hardware demo](https://youtu.be/PRpInFFTKfk) · [Explore the vision experiments](https://github.com/Afwadh4701/robotic-machine-vision)

## Selected projects

<table>
<tr>
<td width="27%" align="center">
<a href="https://github.com/Afwadh4701/agricultural-robot-navigation-ros"><img src="./assets/navigation.png" width="100%" alt="Two routes through the same obstacles"></a>
</td>
<td>
<strong><a href="https://github.com/Afwadh4701/agricultural-robot-navigation-ros">Agricultural robot navigation</a></strong><br>
I compared two local planners in Gazebo. DWA finished faster on average in <strong>23 of 24 conditions</strong>. TEB stopped closer to the goal in all 24.<br>
<a href="https://github.com/Afwadh4701/agricultural-robot-navigation-ros/tree/main/scripts">ROS nodes</a> · <a href="https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/docs/RESULTS.md">Benchmark results</a>
</td>
</tr>
<tr>
<td width="27%" align="center">
<a href="https://github.com/Afwadh4701/robotic-machine-vision"><img src="./assets/stereo.png" width="100%" alt="Two cameras observing a 3D point cloud"></a>
</td>
<td>
<strong><a href="https://github.com/Afwadh4701/robotic-machine-vision">Machine vision for robotics</a></strong><br>
I reconstructed <strong>3,439 points</strong> from a stereo pair with a mean reprojection error of <strong>0.17 px</strong>. I also tracked a moving cup with a Kalman filter.<br>
<a href="https://github.com/Afwadh4701/robotic-machine-vision/tree/main/python">Python</a> · <a href="https://github.com/Afwadh4701/robotic-machine-vision/tree/main/matlab">MATLAB</a> · <a href="https://github.com/Afwadh4701/robotic-machine-vision/blob/main/trajectory.png">Tracking plot</a>
</td>
</tr>
<tr>
<td width="27%" align="center">
<a href="https://github.com/Afwadh4701/webots-epuck-controllers"><img src="./assets/controllers.png" width="100%" alt="An e-puck sensing a box on its path"></a>
</td>
<td>
<strong><a href="https://github.com/Afwadh4701/webots-epuck-controllers">Intelligent robotics with Webots</a></strong><br>
Our team tested three e-puck controllers. I designed <strong>fitness functions and sensory inputs</strong> for the neural controller to reward progress and discourage spinning.<br>
<a href="https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/evolutionary-control/controllers/epuck_starter/fitness.py">Fitness code</a> · <a href="https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/docs/line-states.png">Line-following results</a>
</td>
</tr>
<tr>
<td width="27%" align="center">
<a href="https://github.com/Afwadh4701/temperature-controlled-fan-system"><img src="./assets/fan.png" width="100%" alt="Cooling fan connected to a control circuit"></a>
</td>
<td>
<strong><a href="https://github.com/Afwadh4701/temperature-controlled-fan-system">Temperature-controlled fan</a></strong><br>
I built an <strong>ATmega328P</strong> controller in AVR C. A Python dashboard plots sensor readings and lets you switch between automatic and manual control.<br>
<a href="https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/firmware/main.c">Firmware</a> · <a href="https://github.com/Afwadh4701/temperature-controlled-fan-system#try-the-dashboard-without-a-board">Try it without a board</a>
</td>
</tr>
<tr>
<td width="27%" align="center">
<a href="https://github.com/Afwadh4701/matlab-image-processing"><img src="./assets/fourier.png" width="100%" alt="Cross boundary reconstructed using two, four and ten Fourier coefficients"></a>
</td>
<td>
<strong><a href="https://github.com/Afwadh4701/matlab-image-processing">Image processing in MATLAB</a></strong><br>
How much detail can a compressed shape retain? With <strong>10 Fourier coefficients</strong>, I reconstructed a 44-point outline with an RMS displacement of <strong>0.017 px</strong>.<br>
<a href="https://github.com/Afwadh4701/matlab-image-processing/blob/main/descriptor-comparison.png">Fourier comparison</a> · <a href="https://github.com/Afwadh4701/matlab-image-processing/tree/main/skeletons">Skeleton extraction</a>
</td>
</tr>
</table>

## Team projects

- **Letter sorting gantry** · I helped model a three-axis gantry in Webots and program its control sequence in MATLAB and Stateflow. Our team placed letters within **1.8 mm** of the target in simulation.
- **Data mining and machine learning** · Our team’s EfficientNetB0 model classified food images across **17 classes with 88.27% accuracy**. Our random forest predicted calories from nutrition data with **R² ≈ 0.98**.

<details>
<summary><strong>More experimental results</strong></summary>

- **Rover speed control** · I wrote a Python supervisor that adjusts speed and acceleration using odometry and motion feedback. On a diagonal rut crossing, it reduced mean speed by **11.7%** and added **9.3 seconds** to the trip.
- **Line following** · Our rule-based e-puck controller returned to the line twice after following an obstacle's edge in a 60-second Webots recording.
- **Shape analysis** · I compared three skeleton extraction methods across nine silhouettes to see which branches survived thinning.

</details>

<details>
<summary><strong>Education and experience</strong></summary>

- **MSc Robotics** · Heriot-Watt University Dubai
- **B.Tech Robotics & Mechatronics** · CHRIST University, Bangalore · 9.35/10
- **Exchange programme** · THWS, Schweinfurt, Germany
- **Tenzotech** · Web development and data analysis internship, 2023–2024
- **Strokx Technologies** · Python development internship, 2022, and machine learning internship, 2023

</details>
