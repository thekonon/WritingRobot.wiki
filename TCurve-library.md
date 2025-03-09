In this section will be described the structures, functions and mainly usage of my TCurve module.

# About

TCurve module is used for calculation of a curve that connect two points in a single dimension space. Curve uses 3 different regions - constant accerarion, constant velocity and constant deleration. On the following picture you can see what is what the library produces. Its main goal is to return value of position, that was made by double integration of acceleration. Thanks to the fact that force is proporcional to acceleration, this curve requires constant or zero force.

![Position](https://github.com/user-attachments/assets/6967f461-dc5d-436d-81e9-2b983b3a401e)

## Matematical background

My idea behind this curve is to use constant acceleration (or zero acceleration), double integrate it and suddenly we have the position curve as a function of time. Also its important to keep in mind there is maximal velocity, that mechanical system can withstand.

Given:
* $A_{MAX}$
* $W_{MAX}$
* $\Delta q$

The acceleration can be written as piecewise function:

| Time            | Acceleration $a(t)$ |
|-----------------|---------------------|
| t < $t_{1}$     |   $A_{MAX}$         |
| $t_{1}$  < t < $t_{2}$ | 0            |
| $t_{2}$  < t < $t_{MAX}$ | - $A_{MAX}$ |

Now we can integrate it to get a velocity

| Time            | Velocity $v(t)$       |
|-----------------|---------------------------|
| t < $t_{1}$     |   $A_{MAX} \cdot t + c_1$ |
| $t_{1}$  < t < $t_{2}$ | c_3$ |
| $t_{2}$  < t < $t_{MAX}$ | - $A_{MAX} \cdot t + c_5$ |

And calculate a integration constants:

Velocity in the begining:

$v_1(0) = 0 \longrightarrow c_1 = 0$

Velocity in second section is continuous with first section:

$v_1(t_{1}) = v_2(t_{1})$

$A_{MAX} \cdot t_{1} = c_3$

And last section:

$v_2(t_{2}) = v_3(t_{2})$

$A_{MAX} \cdot t_{1} = - A_{MAX} \cdot t_2 + c_5$
$A_{MAX} \cdot t_{1} + A_{MAX} \cdot t_2 = c_5$

We also know, velocity in the end have to be zero:

$v_3(t_{max}) = 0$

$- A_{MAX} \cdot t_{MAX} + A_{MAX} \cdot t_{1} + A_{MAX} \cdot t_2 = 0$

We can divide whole equation by $A_{MAX}$ (its non - zero) and get important relation:

$t_{max} = t_1 + t_2$

This equation basicly tells us, that both sections with non-zero second deritive has the same time length. It will be usefull later.

Finnaly we get:

| Time            | Velocity $v(t)$       |
|-----------------|---------------------------|
| t < $t_{1}$     |   $A_{MAX} \cdot t$ |
| $t_{1}$  < t < $t_{2}$ | $A_{MAX} \cdot t_{1}$ |
| $t_{2}$  < t < $t_{MAX}$ | - $A_{MAX} \cdot t + A_{MAX} \cdot t_{1} + A_{MAX} \cdot t_2$ |

Now we can integrate it again and get:

| Time            | Position $q(t)$       |
|-----------------|---------------------------|
| t < $t_{1}$     |   $A_{MAX} \cdot \frac{t^2}{2} + c_1\cdot t + c_2$ |
| $t_{1}$  < t < $t_{2}$ | $c_3\cdot t + c_4$ |
| $t_{2}$  < t < $t_{MAX}$ | - $A_{MAX} \cdot t + c_5\cdot t + c_6$ |

Or with known constant substitution:


| Time            | Position $q(t)$       |
|-----------------|---------------------------|
| t < $t_{1}$     |   $A_{MAX} \cdot \frac{t^2}{2} + c_2$ |
| $t_{1}$  < t < $t_{2}$ | $A_{MAX} \cdot t_{1}\cdot t + c_4$ |
| $t_{2}$  < t < $t_{MAX}$ | - $A_{MAX} \cdot \frac{t^2}{2} + (A_{MAX} \cdot t_{1} + A_{MAX} \cdot t_2)\cdot t + c_6$ |

Again conditions for position:

$q_1(0) = 0 \longrightarrow c_2 = 0$

First and second segment have to be continuous

$q_1(t_{1}) = q_2(t_{1})$

$A_{MAX} \cdot \frac{t_1^2}{2} = A_{MAX} \cdot t_{1}\cdot t_1 + c_4$

$-A_{MAX} \cdot \frac{t_1^2}{2} = c_4$

And second and third segment have to be continuous

$q_2(t_2) =  q_3(t_2)$

$A_{MAX} \cdot t_{1}\cdot t_2 -A_{MAX} \cdot \frac{t_1^2}{2} = - A_{MAX} \cdot \frac{t_2^2}{2} + (A_{MAX} \cdot t_{1} + A_{MAX} \cdot t_2)\cdot t_2 + c_6$

_______________

$A_{MAX} \cdot (\frac{t_{max}}{2})^2 - A_{MAX} \cdot t_{max} \cdot (\frac{t_{max}}{2}) = c_4$

$A_{MAX} \cdot (\frac{t_{max}^2}{4}) - A_{MAX} \cdot \cdot (\frac{t_{max}^2}{2}) = c_4$

$c_4 = -A_{MAX} \cdot (\frac{t_{max}^2}{4})$

| Time           | Acceleration $q(t)$ |
|-----------------|-----------------------|
| t < $t_{max}/2$ |   $A_{MAX} \cdot \frac{t^2}{2}$|
| t > $t_{max}/2$ |   $-A_{MAX} \cdot \frac{t^2}{2} + A_{MAX} \cdot t_{max} \cdot t -A_{MAX} \cdot (\frac{t_{max}^2}{4})$ |

So now we have both position functions, but there is still unknown constant $t_{max}$. We can calculate it from condition:

$q(t_{max}) = \Delta q$

where $\Delta q$ is the difference in position - the user input e.g.: user want to move 45° - then its the $\Delta q$. A little bit unlucky is that $t_{max}$ has to be acquired from quadratic equation. On the other hand, if you see the graph of q(t) from the beggining of this page, you can see its symetrical function and we can use that in our benefit. First part of the TCurve is purely quadratical, without linear part -> we don't have to use the quadratic equation formula and remove one of the solution.

What if we say, that we don't care about final $t_{max}$ at all, but we care just about the time in the middle - $t_{mid}$ 

$t_{mid} = \frac{t_{max}}{2}$

Then we can get $t_{mid}$ from equation:

$q(t_{mid}) = A_{MAX} \frac{t_{mid}^2}{2}$

From this we can get:

$t_{mid} = \sqrt{\frac{2\cdot q(t_{mid})}{A_{MAX}}}$

But how to get $q(t_{mid})$? Look closely, again we'll use symetry and we can say:

$q(t_{mid}) = \frac{q(t_{max})}{2}$

And we know what is $q(t_{max})$ - e.g.: angle difference

$t_{mid} = \sqrt{\frac{2\cdot q(t_{max})}{2\cdot A_{MAX}}}$

## Another symetry

Because I'd like to implement one more advance feature in future, I am going to put here one more usefull symetry - again looking at the resulting curve, we can see its symetrical around its middle point.

![Symetry](https://github.com/user-attachments/assets/7e0b157b-2766-43a6-b858-e7d26f43f133)

Imagine you want to calculate a point in the second half on the curve - time point $t_2$, but you want to use value from the first part - because the second is too complicated to implement. Thanks to the symetry you can use value $t_1$ which is equidistant from the center point by $\Xi$, then you can calculate value in $t_2$ as:

$q(t_2) = \Delta q - q(t_1) = \Delta q - q(t_{max} - t_2)$

note that:

$t_{max} - t_2 = \eta$ is the yellow time piece

$q(t_1) = q(t_{max} - t_2)$ is the purple piece

# Calculation / implementation

First of, user has to know 2 values:

* $A_{MAX}$ - Acceleration and decelearation value that is constant during whole time
* $\Delta q$ - total quantity displacement - difference in meters or angle

## TCurve structure

TCurve structure has following fields:

| Field name | Type | Description |
|------------|------|-------------|
| a_max | float | Maximal acceleration / decceleration of quantity in $quantity/s^2$ |
| d_x   | float | Wanted quantity difference in this document its equal to $\Delta q$ |
| sign  | TCurveSign | Enum that tell you if the number is position / negative |
| t_max | float | Time required to finish the curve in s|
| t_mid | float | Time of the middle point in s |
| w_max | float | Maximal speed, was not discussed in this document in $quantity/s$ |


## TCurve init

TCurve_Init(TCurve *curve, float a_max)

Initializes the structure - sets the times to zeros, prepares the structure to be used, sets the a_max.

## TCurve SetPhi

TCurve_SetPhi(TCurve *curve, float a_max)

Sets the d_x and sign in the structure. Than recalculates the times based on matematical background:

$t_{mid} = \sqrt{\frac{\Delta q}{A_{MAX}}}$

$t_{max} = 2\cdot t_{mid}$

$w_{max} = A_{MAX} \cdot t_{mid}$

## TCurve get point

The main function of this library is ofcourse to get a position points of desired curve. 

Function TCurve_get_point(TCurve *curve, float time, float *value)

takes settings the curve and writes a q(time) value to float value pointer.

```cpp
if (time < curve->settings.t_mid) {
    *value = (curve->settings.a_max * time * time / 2) * curve->settings.sign;
} else {
    float new_time = curve->settings.t_max - time;
    *value = (curve->settings.d_x
            - curve->settings.a_max * new_time * new_time / 2) * curve->settings.sign;
}
```

# True TCurve

In previos section was matematically derived how to implement SCurve part of TCurve library. In reallity I'd like to limit velocity to certain maximum. For that reason true TCurve have to be implemented.

## SCurve vs TCurve

SCurve takes only constant acceleration in consideration. What if the required distance is too great and we reach very high velocities? Our mechanical system can be damaged from normal forces (in circular movement) or Coriolis corces. Due to this limitaion I have to introduce true TCurve. It has similar properties as SCurve, but it limits maximal velocity. So new plan is:

- Use constant acceleration to speed up
- If we reach maximum velocity, stop acceleration and use maximum velocity to travel
- use constnant deceleration to slow down

It complicates our computation, but its manageble.

## True TCurve computation


