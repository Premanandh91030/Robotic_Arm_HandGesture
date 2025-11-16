# Robotic_Arm_HandGesture

My project is called Robotic Arm Control Using Hand Gestures.

This project is done by using open CV and arduino tech stack to control the robotic arm via hand gestures.

Usually, robotic arms are controlled using buttons, joysticks, or pre-set programs, which can be difficult to use and not very natural. The main goal of our project was to make controlling a robotic arm easier, more flexible, and more natural by using hand gestures, which also improves human–machine interaction.

To achieve this, we designed a system where the robotic arm can mimic hand gestures in real time. We used Python with OpenCV and MediaPipe to detect the hand movements, and then sent commands to an Arduino Uno to control the servo motors. The arm has four degrees of freedom — base, shoulder, wrist, and gripper — and it moves according to the detected gestures.

The hardware setup includes four servo motors, a voltage regulator, and a step-down transformer, and we used serial communication to send commands in real time between the software and hardware.

As a result, the robotic arm now responds smoothly and accurately to hand gestures, providing a more intuitive and efficient way of contro
