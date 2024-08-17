# Computation
Here I'll describe ideas behind the actual python code. I'll write about advantages, disadvantages, restictions and options I have in this project.

## Basic diagram
Here you can see a digram of a final robot.

<img src="https://github.com/thekonon/WritingRobot/blob/RobotRework/docu/Img/Computation/Comp_new.png" alt="drawing" width="600"/>

It consists of 4 bars, connected in big circle. Two of them are connected to motors at the bottom. In the top edge is a tool that is used by this robot. In most of the cases it will be a pen.

## Variables used in robot module

The UNI from I came from used for inverse kinematics calculation most of the time absolute coordinates - also often called physical. It means they are messured from innertial - non moving static frame. So I am really used to those. Thats the reason I use them as an internal state of robot. When you know the lengths between bars and their angles, you can reconstruct the whole robot. Also its good to notice, that only two angles are independant. So when you set for example position of motors - there is only one solution to the rest of mechanism (ok, ok, I know, its not completely true, becase there are actually 2 possible solution but I'll discuss it later)

