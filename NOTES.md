# Notes for Foxy-Robot 
### (mostly about PID Controller and Vision)

1. Tuning procedure located [here](https://docs.google.com/document/d/1sF1IAuFGIkCQXuEpeI-zgCUvFEkQIopv0LQYdI3mkTg/edit?usp=sharing)
2. Follow-up Improvements:
  a. Add extrapolation to improve control when tag is lost
  b. Change errorDerivative to velocity to simplify the sign management of the dTerm for proper braking, and avoid incorrect acceleration
  c. Measure velocity from odometry instead of vision measurements 
  d. Consider overloading getNewPower to have two implementations:
    * one that accepts an additional Pose2D velocity parameter (which would include the odometry-based velocity)
    * one that doesn't have the extra parameter and instead relies on traditional errorDerivative calculations