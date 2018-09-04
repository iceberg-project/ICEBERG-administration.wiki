Sept 14, 2018:
* In order to inform the use of the ASIFT executable as we port it to the server environment, I ran a performance analysis to see how the executable scales with respect to image size. This will help inform what size tiles we need to use in order to perform ASIFT on high-resolution satellite images.

For this test, the code was run on a 12-core Intel Xeon machine with 48 GB RAM, running Kubuntu 16.04. The absolute numbers obviously depend on the machine being used, but the performance scaling should be consistent across platforms and machines.

![](https://github.com/iceberg-project/ASIFT/blob/mmacferrin/PHASE_1_KEYPOINT_GENERATION/Performance%20Plotting/ASIFT_performance_plots_v2.png)

For this test, two equal-sized square images are used, each part of a WorldView-1 satellite image. Images sizes go from 500 to 6000 pixels on a side, giving 0.5 to 72 Mpx data volumes for image1+image2 (x-axis). The performance of ASIFT memory usage scales approximately linearly with time. (The curve is an A*n + B*sqrt(n) function, but as n grows the performance asymptotes to O(n).)  The execution time scales approximately quadratically with image size, given here in CPU-seconds (divide by ~12 to get the total execution time on the machine with 12 cores, scale accordingly for more highly-parallel machines).

It is obvious we can scale up the time performance by moving to GPU or highly-parallel CPU implementation. I have not rigorously done any testing there but at least so far the algorithm has scaled up nicely (obviously the Rutgers team can test this more formally). We will, however, be constrained by memory no matter which machine we use. Memory limits will determine what size tiles we can use.

------------------------------------------------------------------------------------------------------


Friday 2018.8.31:
ASIFT Performance analysis... useful for guiding tiling exercises for machine-specific implementation.

------------------------------------------------------------------------------------------------------

The past two weeks have been full of much ado about other things. Before leaving for Greenland (4/18), The Boulder team plans to:

* Complete ASIFT Use Case document draft, to more formally flesh-out the diagram I shared last time.
* Re-upload ASIFT source code (my own Git mistake removed those, I'll re-upload).
* Upload a training dataset (images in Alaska).
* Define future testing datasets (primarily Antarctic peninsula)

After 5/28, upon return from Greenland:

* Write Python wrapper around ASIFT C++ module to allow import of other images/data besides PNG, eliminating the dependency on the OpenCV library.
* Define a lightweight performance analysis on memory/CPU growth related to image/tile size on the test images... this will help us define how we need to optimize this when porting to IceBerg infrastructure, and/or a tiling scheme. Already, large tiles break the algorithm, so knowing the memory and CPU requirements for NxM-sized tiles will help.