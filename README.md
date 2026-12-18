# Afwadh Vezhapilly Basheer

**Robotics & Mechatronics Engineer** · Dubai, UAE · [LinkedIn](https://www.linkedin.com/in/afwadh/)

I build controllers for mobile robots and embedded devices. I’m especially interested in how robots can use sensor feedback to adapt to changing terrain.

## Agricultural robot navigation

For my MSc dissertation at Heriot-Watt University Dubai, I used **ROS Noetic and Gazebo** to test how a wheeled robot navigates soft sand, uneven ground and ruts.

I compared two local planners. **DWA** finished faster on average in **23 of 24 test conditions**. **TEB** stopped closer to the goal on average in **all 24**.

I wrote a Python controller that adjusts DWA’s speed and acceleration limits when the robot shows signs of wheel slip or rough motion. When the robot crossed ruts diagonally, the controller reduced average speed by **11.7%** and added **9.3 seconds** to the trip.

## [Temperature-controlled fan](https://github.com/Afwadh4701/temperature-controlled-fan-system)

I wrote the **AVR C** firmware for an ATmega328P that reads a DHT11 sensor and adjusts fan speed using PWM. My **Python desktop app** plots live readings in Tkinter and sends manual speed commands over UART.

[View the circuit](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/assets/circuit-schematic.png) · [Read the firmware](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/firmware/main.c) · [Explore the Python app](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/gui/pythonapp.py)

<details>
<summary><strong>More projects in robotics and machine learning</strong></summary>

- **Letter sorting gantry** · I modelled a three-axis gantry in Webots and helped program its control sequence in MATLAB and Stateflow. Our team placed letters within **1.8 mm** of the target in simulation.
- **Mobile robot controllers** · I compared behaviour-based and evolutionary control in Webots. The behaviour-based e-puck completed **five trials without a collision**.
- **Food image classification and calorie prediction** · Our team's EfficientNetB0 model reached **88.27% accuracy across 17 classes**. Our random forest predicted calories from nutrition data with **R² ≈ 0.98**.

</details>

<details>
<summary><strong>Education and experience</strong></summary>

- **MSc Robotics** · Heriot-Watt University Dubai
- **B.Tech Robotics & Mechatronics** · CHRIST University, Bangalore · 9.35/10
- **Exchange programme** · THWS, Schweinfurt, Germany
- **Tenzotech** · Web development and data analysis internship, 2023–2024
- **Strokx Technologies** · Python development internship, 2022, and machine learning internship, 2023

</details>
