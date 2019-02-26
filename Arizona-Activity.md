# **1 MAR 2019**
Had a conference call with Brian and Brad to work through current issues for automatic atmospheric correction development. Investigating issues with ENVI/Python disagreement and possibility of k-means classification for region of interest selection. Set up tasks for upcoming weeks to address file compression, unification of tiling algorithms, snow mask code, aforementioned issues, and starting the development of the spectral math step. There is a brief powerpoint in the Landcover section of the google drive outlining these issues and tasks. We are also starting to think about which users would be appropriate for the workshop on the landcover front and addressing the questions in the project update template. New imagery was requested from the PGC for Aitcho island where Helen was able to collect data and hopefully will begin the process of offloading this data and comparing it to the images and assessing the accuracy of the correction thus far. 

# **15 FEB 2019**
Caught up with Brian on the reflectance script. Posted to Git to get feedback from Brad because we’ve been having trouble running the script on our own devices. Investigating k-means classification. 

# **1 FEB 2019**
Helen is back in Arizona and Mark will return in a few weeks. Helen was able to collect spectra of snow algae (to compare to penguin guano) and multiple colored landcover surfaces at Aitcho Island for atmospheric correction calibration. Prior to leaving for Antarctica, Helen had a productive visit with Brad and Heather at Stony Brook. We were able to successfully implement a snow mask and begin working through issues with the Dark Object Subtraction and Regression automation algorithm. We are exploring the possibility of using K-Means classification to cluster similar spectra into classes for both atmospheric correction and later for unit classification. The biggest obstacle seems to be tying the spectra to zero at band 8 in order to remove the variation in brightness before clustering. We also hope to use Hieu's shadow algorithm to mosaic a fully non-shadowed Antarctica using images from different times of day for each location. We anticipate the completion of the atmospheric correction automation by the April release. Brian continues to work on the reflection conversion script. 

*Mark and Helen both in the field*

# **7 DEC 2018**
Radian conversion and atmospheric regression scripts updated in git with batch processing ability. Working on the reflectance conversion and better directory management (looking into PGC's code). Lots of imagery troubleshooting...working with Polar Geospatial Center on some errors appearing in imagery reflectance values and acquiring other atmospheric correction models to compare with DOS-R method on Flagstaff and Antarctic imagery. Also exploring options for shadow masks and scene flattening using DEMs. Preparations for field season.

# **9 NOV 2018**
Working on local Flagstaff control study for atmospheric corrections in order to compare different methods with accessible ground truthed data. Began Antarctic field preparations. Looking to test the radian conversion script and make it able to batch process a group of imagery.

# **26 OCT 2018**
Posted half the benchmark images for testing to the drive. Brian (undergrad) cleaned up atmospheric correction script to share soon. Began comparing atmospheric correction results within DOS-R method (same image with different users-Mark & Helen). Helen feels caught up with github, project activity, and how to navigate platforms! Discussed the possibility of December visits to Polar Geospatial Center and Stony Brook meetup for Helen. Will continue to post benchmark imagery with new priority focus on imagery from field locations and begin fieldwork prep. Will also test/compare shadow masks and continue to assist in preprocessing automation steps.

# **12 OCT 2018**
 We welcomed a new undergraduate physics & astronomy major/computer science minor, Brian to our team! Created a python script for the atmospheric regressions relative to band 8 to average atmospheric scattering effects: reads in groups of .txt files from separate photo image folders and returns output file in each image folder with values needed for image correction. Looking into atmospheric correction models and how the accuracy compares to our manual method. Looking into IDL and automation for raw image>T.O.A. image and atmcorr image>surface reflectance image. 

# **30 MAR 2018**
Working through atmospheric correction techniques, including both image-derived and model-based techniques.  This might be a good topic to discuss in the not-so-distant future, considering its ubiquity in characterizing (and quantifying) the spectral properties of surfaces.