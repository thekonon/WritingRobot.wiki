# Computation
Here I'll describe ideas behind the actual python code. I'll write about advantages, disadvantages, restictions and options I have in this project.

## Basic diagram
Here you can see a digram of a final robot.

<img src="https://github.com/thekonon/WritingRobot/blob/RobotRework/docu/Img/Computation/Comp_new.png" alt="drawing" width="600"/>

It consists of 4 bars, connected in big circle. Two of them are connected to motors at the bottom. In the top edge is a tool that is used by this robot. In most of the cases it will be a pen.

## Variables used in robot module

The UNI from I came from used for inverse kinematics calculation most of the time absolute coordinates - also often called physical. It means they are messured from innertial - non moving static frame. So I am really used to those. Thats the reason I use them as an internal state of robot. When you know the lengths between bars and their angles, you can reconstruct the whole robot. Also its good to notice, that only two angles are independant. So when you set for example position of motors - there is only one solution to the rest of mechanism (ok, ok, I know, its not completely true, becase there are actually 2 possible solution but I'll discuss it later)

<img src="https://github.com/thekonon/WritingRobot/blob/RobotRework/docu/Img/Computation/Comp_new_2.png" alt="drawing" width="600"/>

On the img above you can see the bars with lengths l1, l2, l3, l4, and their angle relative to the positive direction of x axis - phi1 ... phi4. You can also see length l5 on the bottom. Top point with name M is the place where tool is placed. Goal is to either set motor angles and see where is the end-point M moving or set position of end-point and compute the angles for motors.

## Inverse kinematics

Goal of inverse kinematics is always to tell you what motor positions you need to provide in order to achieve certain motion. In this case you want to tell where should point M go. So you know X_m and Y_m position of you end point and you need to find angles that satisfies this criteria.

<img src="https://github.com/user-attachments/assets/5bbcb728-12ce-485b-9950-f61d717836fc" alt="drawing" width="600"/>

Lets split our previous diagram into two parts. At first I'll talk about the left part - bars l1 and l2. Lets summarize what you know, and what you need to get:

You know:
* Lengths l1 and l2
* End point M (X_m, Y_m)

What you want to know:
* Angles phi_1 and phi_2

I added a few extra angles to diagram - namely alpha, beta and gamma. If we can find those angles, we can calculate phi_1 and phi_2. 

First step is to calculate the length between motor 1 and point M. We can use Pythagorean theorem for that:

$$|r_M| = \sqrt{X_M^2+Y_M^2}$$

This is implemented in _recalculate method in Robot class as

`rm_abs = sum([i**2 for i in self._r_m])**0.5`

Next step is to calculate angles alpha and beta. For that purpose I'll use cosine law:

$$a^2 = b^2 + c^2 -2bc\cos{(\alpha)} $$

Can be modified to:

$$\alpha = \arccos{\left(\frac{b^2+c^2-a^2}{2bc}\right)}$$

Which is implemented in Robot mixins function file as function law_of_cosine_angle:

`math.acos((b**2 + c**2 - a**2) / (2 * b * c))`

Where $\alpha$ is angle oposite to side a.