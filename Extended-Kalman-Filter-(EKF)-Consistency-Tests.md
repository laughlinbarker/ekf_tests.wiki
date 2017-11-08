This repository contains a Robot Operating System (ROS) project with a small library for testing the consistency of the Extended Kalman Filter (EKF).

In situations where a ground truth is not available against which one can evaluate the results of an EKF, it is less obvious as to how one can be confidant in the results of their estimator.

This package provides two online statistical tests, which examine whether the statistics of a finite number of samples are consistent with their theoretical statistical properties. These properties are given in [1]:

1. The state errors should be acceptable as zero mean and have magnitude commensurate with the state covariance as yielded by the filter.
2. The innovations should also have the same property.
3. The innovations should be accepted as white.

___
[1]: Bar-Shalom, Y., Li, X.R. and Kirubarajan, T., 2004. Estimation with applications to tracking and navigation: theory algorithms and software. John Wiley & Sons.