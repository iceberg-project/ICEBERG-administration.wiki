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