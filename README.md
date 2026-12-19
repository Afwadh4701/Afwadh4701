<a href="https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/data/line.csv">
  <picture>
    <source media="(max-width: 620px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/epuck-compact.svg">
    <img width="100%" src="./assets/epuck.svg" alt="Afwadh Vezhapilly Basheer, Robotics and Mechatronics Engineer. Controller states from our 60-second e-puck simulation. Select the chart to inspect the recording.">
  </picture>
</a>

**Dubai, UAE** · **MSc Robotics, Heriot-Watt University Dubai, 2026** · [Résumé](https://github.com/Afwadh4701/Afwadh4701/blob/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf) · [Download PDF](https://github.com/Afwadh4701/Afwadh4701/raw/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/afwadh/)

I build and test mobile robots, vision systems and embedded controllers. For my dissertation, I studied how a simulated agricultural rover moves across soft sand and wheel ruts. I wrote a Python supervisor that adjusts the rover’s speed when its measured motion falls behind its commands.

## Robotics and automation

**Open a question to see the result, the evidence and the code.**

<details>
<summary><strong>e-puck navigation</strong> &nbsp; · &nbsp; Can you spot both returns to the line in the chart above?</summary>

The blue sections show our e-puck following the side of an obstacle. It switched back to the yellow line-following state at **22.048 s** and **48.320 s**. The chart uses all 1,875 samples from the [Webots recording](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/data/line.csv).

Our team also tested an evolutionary controller. I worked on its fitness functions and expanded its sensory inputs. We shared the implementation, poster, video and documentation.

![How wheel asymmetry and obstacle direction affect the evolutionary controller’s reward](https://raw.githubusercontent.com/Afwadh4701/webots-epuck-controllers/main/docs/fitness.png)

[Webots project](https://github.com/Afwadh4701/webots-epuck-controllers) · [My fitness function work](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/evolutionary-control/controllers/epuck_starter/fitness.py) · [Original plots](https://github.com/Afwadh4701/webots-epuck-controllers/tree/main/docs/original)

</details>

<details>
<summary><strong>Agricultural rover</strong> &nbsp; · &nbsp; Which planner finished first on soft sand?</summary>

In the full soft-sand crossing, **TEB finished in 23.40 seconds** and DWA took 26.46 seconds. This was the only one of 24 conditions where TEB finished sooner. TEB stopped closer to the goal in every condition.

[Compare the recorded times](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/analysis/scenario1/dwa_vs_teb_scenario1_comparison.csv) · [ROS and Gazebo project](https://github.com/Afwadh4701/agricultural-robot-navigation-ros)

<details>
<summary><strong>What changed when I enabled the speed supervisor?</strong></summary>

On the diagonal rut crossing, the supervisor reduced mean odometry speed by **11.7%** and added **9.28 seconds** to the run. It adjusted velocity and acceleration limits while the planner chose the route.

![Mean odometry speed in three runs with and without the supervisor](https://raw.githubusercontent.com/Afwadh4701/agricultural-robot-navigation-ros/main/analysis/figures/supervisor_odom_speed_comparison.png)

[Velocity supervisor](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/scripts/safety_velocity_supervisor.py) · [All four figures](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/docs/RESULTS.md)

</details>
</details>

<details>
<summary><strong>Letter sorting gantry</strong> &nbsp; · &nbsp; Where would a letter addressed to “Maya Khan” go?</summary>

**Shelf 2.** Our simulated sorting system uses the first letter of the surname. The conveyor moves the letter through the OCR reading area to a pickup point. A Stateflow supervisor coordinates the conveyor and gantry so the gantry can pick up the letter and place it on the selected shelf.

| Surname initial | A–F | G–L | M–R | S–Z |
| --- | --- | --- | --- | --- |
| Destination | Shelf 1 | **Shelf 2** | Shelf 3 | Shelf 4 |

If the system still cannot classify a letter after retrying, it sends it to the unknown drop. I contributed to the simulation and control sequence with the team using MATLAB, Simulink and Stateflow.

</details>

## Vision and embedded systems

<details>
<summary><strong>Machine vision</strong> &nbsp; · &nbsp; Does a smoother track always follow the cup more closely?</summary>

The Kalman filter briefly overshot the red cup when it stopped. In my Python replay, jitter fell by **29.8%**. The video has no ground-truth trajectory, so I could measure smoothness but couldn’t establish absolute position accuracy.

![Measured and Kalman-filtered cup positions from the Python replay](https://raw.githubusercontent.com/Afwadh4701/robotic-machine-vision/main/trajectory.png)

[Watch the original clip](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/Robot.mp4) · [Python tracker](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/python/track.py) · [Camera calibration and 3D imaging](https://github.com/Afwadh4701/robotic-machine-vision/tree/main/matlab)

</details>

<details>
<summary><strong>Temperature-controlled fan</strong> &nbsp; · &nbsp; What happens when the sensor reads 24 °C?</summary>

At the default lower threshold the fan command jumps from 0 to **100 out of 255**. At 30 °C it reaches full output. I connected an ATmega328P to a DHT11, LCD and motor driver, then built a Python dashboard for monitoring and manual override.

| Prototype | Live readings |
| --- | --- |
| ![Physical fan and controller](https://raw.githubusercontent.com/Afwadh4701/temperature-controlled-fan-system/main/assets/hardware-running.jpg) | ![Temperature and controller readings in the Tkinter dashboard](https://raw.githubusercontent.com/Afwadh4701/temperature-controlled-fan-system/main/assets/gui-analytics.png) |

[Watch the prototype](https://youtu.be/PRpInFFTKfk) · [Circuit diagram](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/assets/circuit-schematic.png) · [Embedded C firmware](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/firmware/control.h)

</details>

<details>
<summary><strong>Image processing</strong> &nbsp; · &nbsp; How many Fourier coefficients bring back the corners?</summary>

I traced a cross with 44 boundary points. Two coefficients produce a near circle. With ten, the root mean square displacement drops to **0.017 pixels**.

![The same outline reconstructed with increasing numbers of Fourier coefficients](https://raw.githubusercontent.com/Afwadh4701/matlab-image-processing/main/descriptor-comparison.png)

[MATLAB code](https://github.com/Afwadh4701/matlab-image-processing/blob/main/transforms/fourier_boundary.m) · [Skeleton extraction](https://github.com/Afwadh4701/matlab-image-processing/tree/main/skeletons) · [All experiments](https://github.com/Afwadh4701/matlab-image-processing)

</details>

<details>
<summary><strong>Food classification</strong> &nbsp; · &nbsp; What did we learn from photos and nutrition data?</summary>

Our team trained EfficientNetB0 to recognise **17 food categories** with **88.27% accuracy**. In a separate regression task, we used nutrition data to predict calories. Random forest achieved **R² ≈ 0.98**. The code stays in our private team repository.

</details>

## Project repositories

[ROS navigation](https://github.com/Afwadh4701/agricultural-robot-navigation-ros) · [Webots controllers](https://github.com/Afwadh4701/webots-epuck-controllers) · [Machine vision](https://github.com/Afwadh4701/robotic-machine-vision) · [Fan controller](https://github.com/Afwadh4701/temperature-controlled-fan-system) · [Image processing](https://github.com/Afwadh4701/matlab-image-processing)

<details>
<summary><strong>Education and internships</strong></summary>

- **MSc Robotics** · Heriot-Watt University Dubai · 2025–2026, completed
- **B.Tech Robotics and Mechatronics** · CHRIST University, Bangalore · 2020–2024 · GPA 9.35/10
- **Exchange programme** · THWS, Schweinfurt, Germany · Machine vision, industrial robotics and automation
- **Tenzotech** · Web development and data analysis intern · 2023–2024
- **Strokx Technologies** · Machine learning intern in 2023 and Python development intern in 2022

</details>
