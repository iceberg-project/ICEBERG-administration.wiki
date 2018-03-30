* Re-upload ASIFT source code (my own Git mistake removed those, I'll re-upload).
* Upload a training dataset (images in Alaska).
* Write Python wrapper around ASIFT C++ module to allow import of other images/data besides PNG.
* Run a lightweight performance analysis on memory/CPU growth related to image/tile size... this will help us define how we need to optimize this when porting to IceBerg infrastructure, and/or a tiling scheme. Already too large of tiles break the algorithm, so knowing the memory and CPU requirements for NxM-sized tiles will help.
