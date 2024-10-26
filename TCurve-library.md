In this section will be described the structures, functions and mainly usage of my TCurve module.

# About

TCurve module is used for calculation of a curve that connect two points in a single dimension space. I made it to easily implement constant acceleration and deceleration. On the following picture you can see what is what the library procudes. Its main goal is to return value of position (red line), that was made by double integration of the blue line (acceleration). Thanks to the fact that force is proporcional to the second deritive of position, this curve is constant force curve.

![Comparison](https://github.com/user-attachments/assets/4a5e2c21-6d67-4f8e-a67f-e19c7c14176b)

