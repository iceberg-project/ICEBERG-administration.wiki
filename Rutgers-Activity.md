## 08/7/2020

### Aymen
* Aymen is working on implementing IWP wrapper to terminate the code whenever the result (.shp files) are written on the local file system of the remote resource.
* Aymen as a part of the CI task to transition the Middleware to notebooks, is reading about the Juputerhub.

### Giannis
* Updating Rivers entk script to run at scale

## 07/10/2020

* Giannis and Aymen transitioned ICEBERG-middleware to python 3 and updated the penguins and middleware packages.

## 06/11/2020

## Aymen
* Aymen Integrated the Penguins use case with the ICEBERG-MIDDLEWARE under this pull request [here](https://github.com/iceberg-project/ICEBERG-middleware/pull/30)
* Aymen downgraded the IWP-env packages and disabled the `Tenforflow` warnings in an attempt to make the IWP code exist execution normally (Failed). 
## 05/15/2020

### Giannis
* Debugging Gulf coast use case pipeline.

### Aymen
* Developing IWP EnTK pipeline (work is on hold now due to this ticket [#9](https://github.com/iceberg-project/Ice_wedge_polygons/issues/9))

## 05/01/2020
### Aymen
* Decomposed the IWP main code into (Divide-Inference-Stitch).
* Restructured the code from MPI fashion to serial fashion (no internal parallelization) [here](https://gist.github.com/AymenFJA/3ef7caf69b261ee16afa2b7c7f5e9db8).
* We have profiled the code in a slightly different way to define the bottlenecks of the code using `vprof heatmap`:

     ```
     from vprof import run
     def divide(input_image)
         some work
     run.runner(divide,input_image)
     ```

* We target three important metrics here: (1)Execution time (TX) and (2)Physical memory consumption (MEM) and GPU usage.
* We have profiled 1 GeoTIFF image with a size of 1.6 GB (20,000 x 18,500 pix) on `XSEDE Bridges` using `2 P100 GPUs`:
     ```
     Divide image profiling (CPU only): 
     TX  : 47.52 seconds.
     MEM : 2097 MB.
     ```
     ```
     Inference image profiling (GPU/CPU): 
     TX  : 55 minutes.
     MEM : 12.06 MB.
     GPU : +-----------------------------------------------------------------------------+
           | Processes:                                                       GPU Memory |
           |  GPU       PID   Type   Process name                             Usage      |
           |=============================================================================|
           |    0      3208      C   ...n/anaconda3/envs/polygons/bin/python3.6 15649MiB |
           |    1      3209      C   ...n/anaconda3/envs/polygons/bin/python3.6 15649MiB |
           +-----------------------------------------------------------------------------+
    ```

    ```
    Stitch Image profiling (CPU only): 
    TX  : 52.12 seconds.
    MEM : 895 MB.
    ```
* Implementing the IWP PST model (the first stage is done [here](https://gist.github.com/AymenFJA/d5627a061d47584575a0bf06b9b0983b))

### Giannis
* Started developing the workflow script for Gulf Coast

## 04/17/2020
### Giannis

* Working on ICEBERG-middleware issues #16 and #27

### Aymen

* The IWP issue is solved(Today) and thanks to XSEDE help desk.
* Working on Profiling the IWP code.
* Working on integrating the Penguins to the Middleware.
* Working on Ticket [#14](https://github.com/iceberg-project/Penguins/issues/14)

## 03/20/2020
### Aymen
* Integrated the Penguins use case with the middleware.
* Working on profiling the IWP code.
* The next steps are:
```
  1. Implement the IWP use case as stages and tasks using the PST model with EnTK.
  2. Execute the IWP use case at scale.
```
### Giannis

## 03/06/2020
### Giannis
* Finalized code for executing rivers use case at scale

### Aymen

* Working on the Geolocation use case for an extended version of the eScience paper.
* Working on integrating Penguins with the middleware

## 02/21/2020
### Giannis
* Working on Gulf coast use case. I am able to run based on the latest instructions from Tyler.

### Aymen

* Aymen is still working on the Geolocation use case for the extended paper (eScience 2019). 
 if you are interested in the work please check my commits :).  [https://github.com/iceberg-project/Geolocation](https://github.com/iceberg-project/Geolocation)

## 02/07/2020

### Giannis


### Aymen

* Aymen is working on the Geolocation use case for the extended paper (eScience 2019). 
 if you are interested in the work please check my commits :).  [https://github.com/iceberg-project/Geolocation](https://github.com/iceberg-project/Geolocation)

## 1/10/2020

### Giannis
* Finalizing XRAC proposal for 2020.
* Working on [issue #16](https://github.com/iceberg-project/ICEBERG-middleware/issues/16) of ICEBERG-middleware

### Aymen 
* Working on IWP. 
* Working on an extended version of eScience paper

## 12/13/2019

### Giannis
* Testing Gulf coast use case on Bridges.
* Finalizing XRAC proposal for 2020.
* Working on [issue #16](https://github.com/iceberg-project/ICEBERG-middleware/issues/16) of ICEBERG-middleware

### Aymen 
* Got access to Ehsan GPU-AI allocation and based on this ticket [here](https://github.com/iceberg-project/Ice_wedge_polygons/issues/4).
* Opened another ticket regarding the IWP `iwp_inference.py` code not running on Bridges and based on this ticket here [here](https://github.com/iceberg-project/Ice_wedge_polygons/issues/5). 
* Working on running the entire provided Penguins dataset using (RADICAL-Pilot) script and based on this ticket [here](https://github.com/iceberg-project/Penguins/issues/12)

## 11/15/2019

### Aymen 

* IWP : We had a meeting with Ehsan, and we are working on fixing the code to run on Bridges. 

## 11/1/2019

### Giannis
* Tested Gulf coast use case on Bridges.
    * Environment used: Conda Python 3.7 with `scikit-image` and `goal` installed by `conda-forge` channel
    * Found a series of syntax errors. [Ticket](https://github.com/USF-IMARS/wv2-processing/issues/23)
* Reviewed [Seals issue 62](https://github.com/iceberg-project/Seals/issue/62) [pull request](https://github.com/iceberg-project/Seals/pull/63) from Brad

### Aymen
* Working on fixing `gdal` polygon readings on Bridges.


## 10/18/2019

### Giannis 

### Aymen 
* Still trying to run the IWP code on Bridges with P100 GPUs.
* Working with Ehsan on the ticket (DL model).
 
## 10/4/2019

### Giannis

### Aymen
 * Working on porting IWP code to P100 nodes.
 * Requested imagery from Ehsan in this ticket https://github.com/iceberg-project/Ice_wedge_polygons/issues/2

## 9/20/2019

### Giannis
* Fixed ICEBERG Seals python dependencies for Bridges and uploaded a new release on PyPI.
* Working towards ICEBERG-middleware release.
* Created a Jetstream image for ICEBERG middleware. Working with TACC to resolve deployment issues.
* Creating presentation for eScience conference

### Aymen

## 8/23/2019

### Giannis

### Aymen

* Penguins RP code is ready to run and merged with ICEBERG release.
* Strong/Weak Scaling experiments are coming soon.
* IWP code requires GPU-AI nodes require a proposal to get access to them.

## 8/09/2019

### Giannis
* ICEBERG Seals v1.2.1 uploaded in PyPi
* ICEBERG Middleware development is progressing. It gets installed from PyPi with the named as ICEBERG. Currenctly testing Seal use case support.

### Aymen
* Penguins RP Code was implemented and under the testing [here](https://github.com/icebergproject/Penguins/tree/feature/rp_script/src/rp_script).
* Pull request from /feature/rp_script to /devel was created.
* Running and profiling the IWP code on Bridges.
## 7/12/2019

### Giannis
* Create a pipeline to execute the Rivers use case on Bridges. It currently succeeds with 3 images. [Pull Request #14](https://github.com/iceberg-project/Rivers/pull/14)
* ICEBERG Middleware development is progressing. Included a dataset discovery class. Next step is to include the Seals use case.
* Preparing ICEBERG middleware to be installable through PyPi.
* eSciense paper, titled "Workflow design analysis for High resolution satellite Image analysis" was accepted. Starting working on addressing reviewers comments.

### Aymen
* Create a Radical Pilot Penguins code.
* A new branch under Penguins repository was created [here](https://github.com/iceberg-project/Penguins/tree/feature/rp_script/src).
* Pull request will be created soon to merge both branches.

## 6/28/2019

### Giannis
* Executed Rivers code on Bridges. Working on a pipeline to run at scale.
* Started working on ICEBERG middleware to support Seals.

### Aymen

* Executed Penguins code on Bridges successfully.
* Designed and implemented Radical Pilot code for the Penguins use case, code is in testing mode here [RP_penguins](https://gist.github.com/AymenFJA/fafe672199f68c3b743f921f153e4e25).
* PR from minor_fix to devel is merged now.
* Ticket [#7](https://github.com/iceberg-project/Penguins/issues/7) is solved and closed.
* Testing the rp_penguins.py code on bridges.
* scale experiments are coming soon (The entire penguin's dataset).
## 5/31/2019

### Giannis
* Submitted a paper to eScience 2019. Acceptance notification is July 8th. An arxiv version of the paper can be found [here](https://arxiv.org/abs/1905.09766)
* Started working on Rivers use case. First priority is to run the code on PSC Bridges.

### Aymen
* Working on Bridges RP code.
* Debugging Penguins code. 

## 5/17/2019

### Giannis
* Writing a paper based on the Seals use case. Title: **Workflow Design Analysis for High Resolution Satellite Image Analysis**

### Aymen
1. #### ASIFT
* Tile_planner.py (verbose) bug fixed.
* Ticket [#30](https://github.com/iceberg-project/ASIFT/issues/30) is officially closed now.
* mmacferrin pull request was accepted and merged with devel branch.
2. #### Penguins
* Working on running Penguins code on Bridges, issue [#7](https://github.com/iceberg-project/Penguins/issues/7) still not solved.
* New ticket was opened regarding the hardcoded file paths in the penguins repo, issue [#8](https://github.com/iceberg-project/Penguins/issues/8).  

## 5/3/2019

### Aymen
* Created Anaconda environment to run the penguins code on XSEDE Bridges.
* Testing the Penguins code on Bridges is failing due to this ticket [#7](https://github.com/iceberg-project/Penguins/issues/7).
* Working on closing the current pull request for the ASIFT use case.
* Working on Matching the Aerial and Satellite images (provided by Heather and Brad).

## 4/19/2019

### Aymen
* Closing tickets [#31](https://github.com/iceberg-project/ASIFT/issues/31),[#30](https://github.com/iceberg-project/ASIFT/issues/30),[#24](https://github.com/iceberg-project/ASIFT/issues/24).
* Working on testing and profiling the Penguins code on bridges .

## 4/5/2019

### Giannis
* Created an ICEBERG command line. There is an open [Pull Request](https://github.com/iceberg-project/ICEBERG-middleware/pull/4) discussing bugs and usability of the command.
* Writing a paper based on the Seals use case. Deadline April 29th.


### Aymen
* Implementing fully working pipeline (Image parsing - Keypoint Generating - Ransac filter).
* Creating a unit test for the Image parser.
* Creating PR for feature/entk, under review.
* Closing tickets [#19](https://github.com/iceberg-project/ASIFT/issues/19), [#20](https://github.com/iceberg-project/ASIFT/issues/20), [#22](https://github.com/iceberg-project/ASIFT/issues/22), [#23](https://github.com/iceberg-project/ASIFT/issues/23), [#25](https://github.com/iceberg-project/ASIFT/issues/25), [#27](https://github.com/iceberg-project/ASIFT/issues/27).

## 3/22/2019

### Giannis

* Working on the Seal use-case experimental design.
* Did a spot check memory profiling in the tilling and GPU tasks. Tiling task memory usage cannot be explained by image - maximum reached 20GBs. We hypothesize it may be affected by the image attributes. CNN remains at 2 GBs regardless of image size. Currently, this reduces the maximum concurrency to 4 tiling tasks and 2 GPU tasks.
* fast_imas_IPOL is now cloned under iceberg project.

### Aymen
* Fixing Ransac code based on the [issue 27](https://github.com/iceberg-project/ASIFT/issues/27).
* Pull request [fix_issue27](https://github.com/iceberg-project/ASIFT/pull/29) was merged.
* Implementing the EnTK pipeline with 2 stages (Keypoints generation and Ransac filter).
* Working on a new experiment to characterize the performance of the entire EnTK pipeline.
* Working with Giannis to characterize different tiling methods.
* issue 22 and 27 are closed now.


## 3/1/2019
* Giannis is working on the Seal use-case experimental design.
* 4D geolocation descriptors (Phase1 keypoints generation) characterization. We did characterize the performance of the 
  fast_imas_IPOL for (Surf-Sift-RootSift),and we characterized the CudaSift descriptor as well.
* The performance characterization was done in terms of TTX (Total time to execute) .
* We have used GeoTIFF LANDSAT Image mosaic of Antarctica (LIMA) for testing part.
* We started with 2000 x 2000 pixels tiles up to 5000 x 5000 tiles.
* We did not apply any image transformations on the image Paris.
* Performance characterization was done on XSEDE Bridges.

![https://i.ibb.co/RDN5mB9/TTX-Aymen.jpg](https://i.ibb.co/zhXLXMZ/sift-surf-rsift.png)


## 2/15/2019
* Seals release v1.1 is done!
* Giannis created a Testing Protocol document. Link: [[Testing Guidelines]]
* Giannis introduces a new experimental implementation for the Seals use case.
* Meeting Notes between Aymen and Mike. Giannis and Matteo participated as well:
    1.	ASIFT workflow Diagram will be updated by adding another stage “Image preprocessing”.
    2.	Current Key points generation algorithm is default SIFT.
    3.	Measure the accuracy of each descriptor (currently only human verification can measure how accurate-Mike will update this). 
    4.	Characterizing the current ASIFT implementation (SIFT/Root SIFT/SURF) in terms of TTX, false positive and false negative matches.
    5.	Command Line Interface ticket #15 (closed).
    6.	Read me files ticket #21 (closed).
    7.	Forking the ASIFT GitHub repo.
    8.	Aymen is compiling and executing the new ASIFT code.
    9.	If the code passed the compiling and processing step Aymen will adapt the code in the EnTK pipeline and will start working on the weak and strong scaling.


## 2/1/2019
* Aymen created new performance characterization between the current CPU(SIFT/ROOT-SIFT) implementation the plot is [here](http://js-168-10.jetstream-cloud.org:10000/notebooks/ICEBERG/EnTK_Experiments/ASIFTv2.1_Profiling_Bridges_Data/ASIFTv2.1_profiling%20.ipynb)
* We executed the whole dataset and found a bug in the code. This resulted to PR [#48](https://github.com/iceberg-project/Seals/pull/48) 
* The underlying infrastructure under utilize the resources. We are investigating to understand.
 

## 1/18/2019
* Executed Seals Use Case with all images. Working on understanding performance and creating an execution model. [Profiling Notebook](http://js-157-203.jetstream-cloud.org:8888/notebooks/ICEBERG/testingSeals/src/entk_script/ActualExecution3096images.ipynb)
* Working on Validation Suite and README files for users.
* [Seals Milestone progress](https://github.com/iceberg-project/Seals/milestones)
* Aymen created plots for the GPU SIFT compared to the CPU SIFT.[Notebook](http://js-168-10.jetstream-cloud.org:10000/notebooks/ICEBERG/EnTK_Experiments/ASIFTv2.1_Profiling_Bridges_Data/ASIFTv2.1_profiling%20.ipynb)


## 1/4/2019
* Executed Seals Use Case with 3096 actual images. [Profiling Notebook](http://js-157-203.jetstream-cloud.org:8888/notebooks/ICEBERG/testingSeals/src/entk_script/ActualExecution3096images.ipynb)
* [Seals Milestone progress](https://github.com/iceberg-project/Seals/milestones)
* Aymen created plots for the GPU SIFT compared to the CPU SIFT.[Notebook](http://js-168-10.jetstream-cloud.org:10000/notebooks/ICEBERG/EnTK_Experiments/ASIFTv2.1_Profiling_Bridges_Data/ASIFTv2.1_profiling%20.ipynb)


## 12/21/2018
* Pull Request [#42](https://github.com/iceberg-project/Seals/pull/42) of the Seals repo provides a fully tested infrastructure for the Seals use case.
* [Seals Milestone progress](https://github.com/iceberg-project/Seals/milestones)
* Aymen is running another stress test(CPU-ASIFT) [here](http://js-168-10.jetstream-cloud.org:10000/notebooks/ICEBERG/EnTK_Experiments/ASIFTv2.1_Profiling_Bridges_Data/ASIFTv2.1_profiling%20.ipynb) with the current dataset and replicating Mike's results.
* Aymen is investigating and profiling the (GPU-ASIFT) [here](https://www.researchgate.net/profile/Valeriu_Codreanu/publication/259640799_GPU-ASIFT_A_fast_fully_affine-invariant_feature_extraction_algorithm/links/0deec52d02f35658a5000000/GPU-ASIFT-A-fast-fully-affine-invariant-feature-extraction-algorithm.pdf?_sg%5B0%5D=Q3hDSZc9XLgtJ7CKoUZkW0MOrqUljk-H2qd59Ay3TG6uLjjUemuIHVO-R9CBj99bcm_zpI2J-1A5BGdseJoIWA.ml339bQUp1xGDdBVGd8q6U8DIlOLPygDG_iA_jtA0C2V3XpkPZ-8I7z5ZJefFqlGj7hfQKkIt1Q8DUP4umroVA&_sg%5B1%5D=CEZmoYuBkEGDuYnYFswtK-bXI6HHLiwXuZGCRUVxm2FSHJECDAF3P5D8jvsttPpaiwwCe_HObND3oQcPO4dDrbXM78GZ21hp4M0ianw0RcQS.ml339bQUp1xGDdBVGd8q6U8DIlOLPygDG_iA_jtA0C2V3XpkPZ-8I7z5ZJefFqlGj7hfQKkIt1Q8DUP4umroVA&_iepl=)


## 12/7/2018
* Executing a scaling test on Bridges up to 4608 tasks using the actual implementation for the milestone. Preliminary data can be found [here](http://js-157-203.jetstream-cloud.org:8888/notebooks/ICEBERG/ScalingTest/EnTKScaling/EnTKScalingTests.ipynb)
* [Seals Milestone progress](https://github.com/iceberg-project/Seals/milestones)
* Testing infrastructure with actual images.
* Aymen updated the ASIFT Jyputer Notebook and added a brief explanation about the generated plots.The Preliminary Plots can be found [here](http://js-168-10.jetstream-cloud.org:9999/notebooks/ICEBERG/EnTK_Experiments/ASIFTv2.1_Profiling_Bridges_Data/ASIFTv2.1_profiling%20.ipynb)


## 11/9/2018
* Executing a scaling test on Bridges up to 4608 tasks using the actual implementation for the milestone. Preliminary data can be found [here](http://js-157-203.jetstream-cloud.org:8888/notebooks/ICEBERG/ScalingTest/EnTKScaling/EnTKScalingTests.ipynb)
* [Seal Milestone progress](https://github.com/iceberg-project/Seals/milestones)
* Aymen updated the ASIFT Jyputer Notebook and added a brief explanation about the generated plots.The Preliminary Plots can be found [here](http://js-168-10.jetstream-cloud.org:9999/notebooks/ICEBERG/EnTK_Experiments/ASIFTv2.1_Profiling_Bridges_Data/ASIFTv2.1_profiling%20.ipynb)


## 10/25/2018
* Executed a scaling test on Bridges up to 4608 tasks were submitted [issue](https://github.com/iceberg-project/Seals/issues/37). We are executing more tests on 4608 and slowly moving to the full blown use case.
* [Seal Milestone progress](https://github.com/iceberg-project/Seals/milestones)
* Giannis worked on Seals SRS with Brad
* Aymen Profiled the ASIFTv2.1 and crerated this notebook [here](http://js-168-10.jetstream-cloud.org:9999/notebooks/ICEBERG/EnTK_Experiments/ASIFTv2.1_Profiling_Bridges_Data/ASIFTv2.1_profiling%20.ipynb)


## 10/12/2018
* Giannis resolved the EnTK issues that Brad faced in issue [#33 of the Seals Repo](https://github.com/iceberg-project/Seals/issues/33) and updated EnTK instructions.
* Giannis restructured the Seals repo.
* [Seal Milestone progress](https://github.com/iceberg-project/Seals/milestones).
* Aymen Last Monday (october/8/2018) Meeting with Mike : 
  1. Aymen opened a ticket for the ASIFT_SRS document link for the ticket is [HERE](https://github.com/iceberg-project/ASIFT/issues/10).
  2. Aymen opened a ticket for the ASIFT PHASE2(RANSAC QUALITY FILTER) with Mike to follow the progress of the Phase2 
     ticket is [HERE](https://github.com/iceberg-project/ASIFT/issues/11).
  3. Aymen and Mike decided to redesign the workflow diagram for Phase3 and Phase4.
  4. Aymen is profiling the ASIFTv2.1 without the EnTK on Bridges.


## 9/28/2018
* Aymen Implemented the adaptive EnTK script based on the new ASIFTv2.1 supporting GEOTIF imagery using GDAL python library [ASIFTv2.1 EnTK Code](https://gist.github.com/AymenFJA/f275e315b2aa3790f4517b8acfceda6f)
* Aymen partially updated the ASIFT srs document and will keep updating the document with the new requirements.
* Aymen Started new experiments for the new Entk ASIFTv2.1 code.
* Giannis implemented feature 4.1 of the SRS document, as well as, Command Line Interface.
* A Pull Request is submitted. Link can be found [here](https://github.com/iceberg-project/Seals/pull/32)


## 8/31/2018
* Identified that the filesystem used and the used method of execution are the main reasons behind the behavior of the strong and weak scaling results. [This notebook](http://js-157-203.jetstream-cloud.org:9999/notebooks/ICEBERG/EnTKexperiments/SealUseCaseReport.ipynb) shows the methodology used.
* We had a meeting with Brad that started laying down the next steps for the two use case under development
* Giannis and Shantenu attended the Earthcude workshop last week.
* Aymen is Investigating different Image matching and Image comparing algorithms.
* Aymen Implemented the adaptive EnTK script and finished the Full Pipeline stages and committed the code to GitHub the 
  code can be found [here](https://github.com/iceberg-project/ASIFT/blob/feature/adaptive/EnTKscript/ASIFTv2_EnTk.py).


## 8/16/2018
* Aymen ran the Strong/weak scaling for the ASIFT(PHASE1) on COMET.
* Aymen created Jupyter Notebook contains all of the plots, the hypothesis of the problem and what is the next step. [here](http://js-168-10.jetstream-cloud.org:9999/notebooks/ICEBERG/EnTK_Experiments/AymenNoteBook.ipynb). password will be shared on slack.
* Giannis further investigates the reasons behind the strong and weak scaling performance numbers (found [here](http://js-157-203.jetstream-cloud.org:9999/notebooks/ICEBERG/EnTKexperiments/SealUseCaseScalingPlotsSameTask.ipynb)).
* Giannis started experimentation with EnTK 0.7.


## 8/3/2018 
* Giannis opened PR for Seals EnTK v 0.7 script. PR is [here](https://github.com/iceberg-project/Seals/pull/8)
* Giannis runs strong and weak scaling experiments with 8 pipelines using a single image. Initial timing notebook can be found [here](http://js-157-203.jetstream-cloud.org:9999/notebooks/ICEBERG/EnTKexperiments/SealUseCaseScalingPlotsSameTask.ipynb). Password will be sent on Slack.
* Aymen developed the ASIFT EnTk script based on the new EntK 0.7. the code is [here](https://github.com/iceberg-project/ASIFT/blob/devel/EnTKscript/ASIFTv2_EnTk.py)
* Aymen started strong and weak scaling experiments on Comet with ASIFT.


## 7/20/2018 
* Giannis develops Seals EnTK script based EnTK 0.7. Code is [here](https://github.com/iceberg-project/Seals/blob/feature/EnTK_v0.7.2/EnTKdevel/entk_script.py)
* Giannis runs strong and weak scaling experiments with 8 pipelines using a single image. Initial timing notebook can be found [here](http://js-157-203.jetstream-cloud.org:9999/notebooks/ICEBERG/EnTKexperiments/SealUseCaseScalingPlotsSameTask.ipynb). Password will be sent on Slack.
* Giannis created [software requirements specification document](https://github.com/iparask/iceberg_meetings/tree/master/srs_documents) to be discussed, after syncing with Matteo.
* Aymen developed the ASIFT EnTk script based on the new EntK 0.7. the code is [here](https://github.com/iceberg-project/ASIFT/blob/devel/EnTKscript/ASIFTv2_EnTk.py)
* Aymen updated ASIFT EnTK script with the latest version of ASIFTv2 code and runs strong and weak scaling experiments on Comet.


## 6/22/2018 
* Giannis finished the development of Seals EnTK script based on ticket [#1](https://github.com/iceberg-project/Seals/issues/1) and [#5](https://github.com/iceberg-project/Seals/issues/5) of the Seal Use Case. Code is [here](https://github.com/iceberg-project/Seals/blob/devel/EnTKdevel/entk_script.py)
* Giannis tested and executed some initial experiments with data provided by Brad. Initial timing notebook can be found [here](http://js-157-203.jetstream-cloud.org:9999/notebooks/ICEBERG/Seals/EnTKdevel/SealUseCaseScalingPlots.ipynb). Password will be sent on Slack.
* Giannis created [development guidelines document](https://github.com/iceberg-project/ICEBERG-administration/wiki/Development,-Branching,-and-Issue-Tracking-procedure) to be discussed.
* Aymen created the first stage from the PST model of the ASIFT use case using the RADICAL-EnTK. Waiting for rest of the [code](https://github.com/iceberg-project/ASIFT/issues/2). Initial script can be found [here](https://github.com/iceberg-project/ASIFT/blob/devel/EnTKscript/Asift_entk.py). Remote execution is delayed due to [RADICAL-Pilot Issue #1638](https://github.com/radical-cybertools/radical.pilot/issues/1638) and [SAGA Issue #676](https://github.com/radical-cybertools/saga-python/issues/676)
* Aymen initiated test on local computer to complete the full pipeline and test it.


## 6/07/2018 
* Aymen is working on building PST model for the  ASIFT Use Case, also working on Stage1 (Phase-1 in the Use_Case (Generate GCPs)) using Entk.
* Giannis finished and tested a RADICAL-Pilot script supporting the Seals use case. Waiting for data to run in scale
* Will executed strong and weak scaling experiments with the Blob detector algorithm. Data with [RADICAL-Pilot](https://github.com/radical-experiments/midas_exps/blob/master/blobDetector/Vanilla/blobdetector_rp_plots.ipynb), data with [Spark](https://github.com/radical-experiments/midas_exps/blob/master/blobDetector/Spark/blobDetector_spark_plotting.ipynb)


## 5/24/2018
* Will executed strong and weak scaling experiments with the Watershed algorithm using RADICAL-Pilot (RP). The data from Strong and Weak scaling can be found [here](https://github.com/radical-experiments/midas_exps/blob/master/watershed/Vanilla/rpV0.47.10/watershed_rp_plots.ipynb). [Python Scripts](https://github.com/radical-cybertools/midas/tree/master/watershed/Vanilla)
* Ioannis finished the watershed [Spark implementation](https://github.com/radical-cybertools/midas/blob/feature/watershed_spark/watershed/Spark/watershed.py). Data from Weak and Strong scaling experiments can be found [here](https://github.com/radical-experiments/midas_exps/blob/master/watershed/Spark/watershed_spark_plotting.ipynb)
* Dask implementation is being debugged. It cannot scale for more than 512 images. Target 4096 images. 
* Ioannis created an [EnTK prototype script](https://github.com/iceberg-project/Seals/blob/devel/EnTKdevel/SealsEnTKPrototype.ipynb) implementing the Seals pipeline as discussed and captured by [Brad's document](https://docs.google.com/document/d/1E79LfwXG1ZJ1fTQiGsDvSggE6BJSDEqAyHKcCxjqgoY/edit?ts=5af5d13e).
* Ioannis and Brad had a hand's on call on how to use EnTK and RADICAL-Pilot.
* Blob detector implementation is left behind mainly due to Watershed Dask implementation.
* Aymen walked through RADICAL-Pilot's and Ensemble Toolkit's documentation. In addition, he is reading for the ASIFT use case


## 5/10/2018
* Will executes strong and weak scaling experiments with the Watershed algorithm using RADICAL-Pilot (RP).
* Dask implementation is ready for testing and experimentation. 
* Ioannis created a [document](https://docs.google.com/document/d/1E79LfwXG1ZJ1fTQiGsDvSggE6BJSDEqAyHKcCxjqgoY/edit?ts=5af5d13e) discussing how the Seals use case can be implemented using the PST model. Edited by Brad
* Ioannis and Will are moving forward implementing a Blob detection algorithm using RP, Dask and Spark. We will try to use the algorithm that exists in the [Seals repo](https://github.com/iceberg-project/Seals/blob/master/blob_detector.py)


## 4/27/2018
* Will started experimenting with the Watershed algorithm using RADICAL-Pilot and running experiments on Comet. Along with Ioannis, he will implement it for Dask and Spark.
* Ioannis is identifying algorithms of interest to create Mini-Apps that will allow to characterize these algorithms. Candidates:
  1) Watershed
  2) Blob detection
  3) Digital Elevation Maps

## 4/13/2018
* Jake and Alex working with Bento have prepared a [status report](https://docs.google.com/presentation/d/18hSIr2bA468MEWNE7zoanU1c6MfMmcss0cCkWrcybjY/edit?ts=5abad9b7#slide=id.p) and will present
* Ash and Raj are developing UCSB use case.  They reported progress to Matteo and Shantenu
* Will is exploring the github, uses cases and examining whether to focus on (i) software engineering and (ii) cyberinfastructure components.
* Ioannis and Will are looking for ways to incorporate details from two papers into the ICEBERG project
  - paper 1 [task-parallelism in molecular dynamics](https://arxiv.org/abs/1801.07630)
  - paper 2 [big-data systems in image analytics](https://arxiv.org/abs/1612.02485)