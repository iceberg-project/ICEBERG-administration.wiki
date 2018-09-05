Sept 14, 2018:
* In order to inform the use of the ASIFT executable as we port it to the server environment, I ran a performance analysis to see how the executable scales with respect to image size. This will help inform what size tiles we need to use in order to perform ASIFT on high-resolution satellite images.

For this test, the code was run on a 12-core Intel Xeon machine with 48 GB RAM, running Kubuntu 16.04. The absolute numbers obviously depend on the machine being used, but the performance scaling should be consistent across platforms and machines.

![](https://github.com/iceberg-project/ASIFT/blob/mmacferrin/PHASE_1_KEYPOINT_GENERATION/Performance%20Plotting/ASIFT_performance_plots_v2.png)

For this test, two equal-sized square images are used, each part of a WorldView-1 satellite image. Images sizes go from 500 to 6000 pixels on a side, giving 0.5 to 72 Mpx data volumes for image1+image2 (x-axis). The performance of ASIFT memory usage scales approximately linearly with time. (The curve is an A*n + B*sqrt(n) function, but as n grows the performance asymptotes to O(n).)  The execution time scales approximately quadratically with image size, given here in CPU-seconds (divide by ~12 to get the total execution time on the machine with 12 cores, scale accordingly for more highly-parallel machines).

It is obvious we can scale up the time performance by moving to GPU or highly-parallel CPU implementation. I have not rigorously done any testing there but at least so far the algorithm has scaled up nicely (obviously the Rutgers team can test this more formally). We will, however, be constrained by memory no matter which machine we use. Memory limits will determine what size tiles we can use.


An example image is posted here, using 2 satellite images over Antarctica's Dry Valleys in 2010 and 2016, using a 2000x2000 pixel tile from each image. The tiles cover roughly the same area, although snow cover and lighting vary somewhat between each image.  The matches (shown by all the lines between the tiles) are split between "good" matches (matching the same location on each image) and "poor" matches. A topologically-consistent version of the RANSAC algorithm will be used to help filter out the bad results. There are 790 matches here, only 1-2 dozen are needed to properly pin down an image, so filtering can be aggressive in these cases. Also, in regions of low contrast (such as the rock formations in the valley), few matches are found, in precisely the non-changinge areas of the image we'd most like to match, so it will be necessary to contrast-scale the images to hopefully pick out these more subtle features.  This will require an order-of-magnitude more processing power (running ASIFT on multiple versions of each source image against multiple versions of each output) but we can discuss how to best scale this up.

**Tiles horizontally aligned:**
![](https://github.com/iceberg-project/ASIFT/blob/mmacferrin/PHASE_1_KEYPOINT_GENERATION/Performance%20Plotting/perftest_2000_2000/output_hori.png)

**Tiles vertically aligned:**
![](https://github.com/iceberg-project/ASIFT/blob/mmacferrin/PHASE_1_KEYPOINT_GENERATION/Performance%20Plotting/perftest_2000_2000/output_vert_rich.png)
------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------------------

The past two weeks have been full of much ado about other things. Before leaving for Greenland (4/18), The Boulder team plans to:

* Complete ASIFT Use Case document draft, to more formally flesh-out the diagram I shared last time.
* Re-upload ASIFT source code (my own Git mistake removed those, I'll re-upload).
* Upload a training dataset (images in Alaska).
* Define future testing datasets (primarily Antarctic peninsula)

After 5/28, upon return from Greenland:

* Write Python wrapper around ASIFT C++ module to allow import of other images/data besides PNG, eliminating the dependency on the OpenCV library.
* Define a lightweight performance analysis on memory/CPU growth related to image/tile size on the test images... this will help us define how we need to optimize this when porting to IceBerg infrastructure, and/or a tiling scheme. Already, large tiles break the algorithm, so knowing the memory and CPU requirements for NxM-sized tiles will help.