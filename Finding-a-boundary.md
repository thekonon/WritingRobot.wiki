# Problems
During testing I encoutered problematic behaviour when trying to set robot end-point beyond singularities. It means mostly weird behavior while switching between controling end-point position and directly motors in simulation. Due to that reason I decided to opereate simulation only in working space or real robot. But what does the working space even is and how can one find it?

## Singularity line
First of all lets show how does robot operate normally:

< insert gif here :) >

You can see what impact have moving only one motor at once, what happened when both motors operate etc.

### Problem
Now imagine you end up your robot in this position:

< insert git :)>

This is what is called as a singular position, because your mechanism no longer have controlable two DOFs and this is also a state into which real robot can never get into. From it there is no point of reaturn and only using kinematics, you can not unstruck your robot. You can only move both motors at once, but they are no longer independant. You would need infinitely large force in order to move it - which is not what real mechanism can do.

## How to find the boundary?
Now, when we know what does it mean to robot to reach singularity, we can find a curve, on which robot is in the singular position. User should not be able to operate in the nearby.

? add mathematics for those statements, Jacobian of the system? show that on the singular line the Jacobian = 0