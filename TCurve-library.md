In this section will be described the structures, functions and mainly usage of my TCurve module.

# About

TCurve module is used for calculation of a curve that connect two points in a single dimension space. I made it to easily implement constant acceleration and deceleration. On the following picture you can see what is what the library procudes. Its main goal is to return value of position (red line), that was made by double integration of the blue line (acceleration). Thanks to the fact that force is proporcional to the second deritive of position, this curve is constant force curve.

![Comparison](https://github.com/user-attachments/assets/4a5e2c21-6d67-4f8e-a67f-e19c7c14176b)

Values that can be seen on the picture above are generated as following: calculate all position points (red one), first and second order are then numerical approximations. But when you use 100 points you can see the aproximation is pretty accurate.

All give here a little bit matematical background for this curve

## Matematical background

My idea behind this curve is to use constant acceleration, double integrate it and suddenly we have the position curve as a function of time.

Given:
* $A_{MAX}$
*
