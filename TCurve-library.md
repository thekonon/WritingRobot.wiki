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
* $\Delta q$

The acceleration can be written as piecewise function:

| Time           | Acceleration $a(t)$ |
|-----------------|-----------------------|
| t < $t_{max}/2$ |   $A_{MAX}$ |
| t > $t_{max}/2$ | - $A_{MAX}$ |

Now we can integrate it to get a velocity

| Time           | Acceleration $v(t)$ |
|-----------------|-----------------------|
| t < $t_{max}/2$ |   $A_{MAX} \cdot t + c_1$ |
| t > $t_{max}/2$ | - $A_{MAX} \cdot t + c_2$ |

And calculate a integration constants:

$v_1(0) = 0 \longrightarrow c_1 = 0$

Calculation of $c_1$ is trivial, issue is with $c_2$:

$v_1(\frac{t_{max}}{2}) = v_2(\frac{t_{max}}{2})$

$A_{MAX} \cdot \frac{t_{max}}{2} = -A_{MAX} \cdot \frac{t_{max}}{2} + c_2$

$2\cdot A_{MAX} \cdot \frac{t_{max}}{2} = c_2$

$c_2 = A_{MAX} \cdot t_{max}$

Finnaly we get:

| Time           | Acceleration $v(t)$ |
|-----------------|-----------------------|
| t < $t_{max}/2$ |   $A_{MAX} \cdot t$ |
| t > $t_{max}/2$ | - $A_{MAX} \cdot t + A_{MAX} \cdot t_{max}$ |

And position can be calculated using another integration:

| Time           | Acceleration $q(t)$ |
|-----------------|-----------------------|
| t < $t_{max}/2$ |   $A_{MAX} \cdot \frac{t^2}{2} + c_3$ |
| t > $t_{max}/2$ |   $-A_{MAX} \cdot \frac{t^2}{2} + A_{MAX} \cdot t_{max} \cdot t + c_4$ |

Again conditions for position:

$q_1(0) = 0 \longrightarrow c_3 = 0$

$q_1(\frac{t_{max}}{2}) = q_2(\frac{t_{max}}{2})$

$A_{MAX} \cdot \frac{(\frac{t_{max}}{2})^2}{2} = -A_{MAX} \cdot \frac{(\frac{t_{max}}{2})^2}{2} + A_{MAX} \cdot t_{max} \cdot (\frac{t_{max}}{2}) + c_4$

$A_{MAX} \cdot (\frac{t_{max}}{2})^2 - A_{MAX} \cdot t_{max} \cdot (\frac{t_{max}}{2}) = c_4$

$A_{MAX} \cdot (\frac{t_{max}^2}{4}) - A_{MAX} \cdot \cdot (\frac{t_{max}^2}{2}) = c_4$

$c_4 = -A_{MAX} \cdot (\frac{t_{max}^2}{4})$

| Time           | Acceleration $q(t)$ |
|-----------------|-----------------------|
| t < $t_{max}/2$ |   $A_{MAX} \cdot \frac{t^2}{2} + c_3$ |
| t > $t_{max}/2$ |   $-A_{MAX} \cdot \frac{t^2}{2} + A_{MAX} \cdot t_{max} \cdot t + -A_{MAX} \cdot (\frac{t_{max}^2}{4})$ |