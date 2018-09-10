Sept 14, 2018:

To inform the use of the ASIFT executable as we port it to the server environment, I ran a performance analysis to see how the executable scales with respect to image size. This will help inform what size tiles we need to use and what stategies of tiling are necessary. I was particularly interested to see which input image (the "Source" image or "Target" image) was the primary bottleneck for performance, i.e. if one mattered more than the other.

For this test, the code was run on a 12-core Intel Xeon machine with 48 GB RAM, running Kubuntu 16.04. The absolute numbers depend on the machine being used, but the performance scaling *should* be consistent across platforms and machines.  I used output from the "/usr/bin/time -l" to record the execution time ("system" + "user" time) and maximum memory used for each ASIFT run.

I ran three sets of tests, with 10 iterations on each data-point:
* Scale both images up, from 500x square (0.25 megapixels) to 7500x square (56.25 megapixels each).
* Scale the "Source" image from 500-7500 pixels, leave the "Target" image constant at 3000x pixels (9 megapixels).
* Leave the "Source" image #1 constant at 3000x3000 pixels, scale the "Target" image from 500-7500 pixels.

![](https://github.com/iceberg-project/ASIFT/blob/mmacferrin/PHASE_1_KEYPOINT_GENERATION/Performance%20Plotting/ASIFT_performance_plots_v2.2.png?raw=true)

Process memory depends upon the size of the LARGEST image, regardless of Source or Target. At N^0.81 with respect to image size, it scales slightly better than linearly (N^1) but worse than square-root (N^0.5). This is quite good, actually. I know that Aymen wanted to see if he could improve memory usage by hand-recoding the SIFT or SURF algorithms, and perhaps it will, but better-than-linear with respect to memory is already quite a good scaling (my virtual machine maxed out at 48 GB, hence the top cutoff in that plot).

Execution time scaled quadratically (N^2) with the geometric mean of the two image sizes. It didn't matter which was larger, Source or Target. Or to put it another way, it scales linearlly (N^1) with the product of the two image sizes. One could attempt circumventing this by using smaller image tiles, but that itself is an N^2 problem (scaling up the number of Source images tiles that need to be compared with each Target image tile), so in the end it wouldn't help. Thankfully, GPU or high-CPU HPC implementations will help this dramatically since farming out multiple tiles to multiple nodes is trivially easy to parallize.

The code for both of these is in the "ASIFT/mmacferrin" branch, I can create a pull request to port it over if you'd like.

This doesn't replace the more formal Strong- and Weak-scaling that Rutgers performs on the final algorithms in HPC implementations. This gives me enough information to know how to move forward with a tiling approach since we will need it for WorldView images that range between 100 megapixels to 2 gigapixels apiece. Thankfully the ASIFT 2.1 executable allows for trivially easy tiling for GeoTIF images, it just requires us to do bookkeeping with implementation and the results. I have a clear picture of what needs to be done to do this, and could give a desription to Brad or Aymen if they'd rather pick that up.

An example ASIFT'ed image is posted here, using 2 WorldView satellite tiles over Antarctica's Dry Valleys in 2010 and 2016, respectively, using a 2000x pixel (4 Mpx) tile from each image. The tiles cover roughly the same area, although snow cover & lighting vary between them.  Keypoint matches (shown by all the lines between the tiles) are split between "good" matches (matching the same location on each image, indicated by more-or-less horizontal lines) and "poor" matches going all over diagonally. A topologically-consistent version of the RANSAC algorithm will be used to help filter out the "poor" results. There are 790 matches here, only 1-2 dozen are needed to properly pin down an image, so filtering can be aggressive. Also, in regions of low contrast (such as the rock formations in the valley), few matches are found, in precisely the non-changinge areas of the image we'd most like to match, so it will be necessary to contrast-scale the images to hopefully pick out these more subtle features.  This will require an order-of-magnitude more processing power (running ASIFT on multiple versions of each source image against multiple versions of each output) but we can discuss how to best scale this up.

Tiles horizontally aligned:
![](https://github.com/iceberg-project/ASIFT/blob/mmacferrin/PHASE_1_KEYPOINT_GENERATION/Performance%20Plotting/perftest_2000_2000/output_hori.png?raw=true)

Tiles vertically aligned:
![](https://github.com/iceberg-project/ASIFT/blob/mmacferrin/PHASE_1_KEYPOINT_GENERATION/Performance%20Plotting/perftest_2000_2000/output_vert.png?raw=true)

Again, I can iterate with Aymen and/or Brad offline about the best way to iterate forward in the next month. I can move forward either on the tiling and/or on the contrast- enhancements and RANSAC filtering.

- Mike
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