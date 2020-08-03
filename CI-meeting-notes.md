# 07/31/2020
Attendees: Heather, Brad, Aymen, Giannis, Matteo, Shantenu
1) End User docs
- Create new tab for 'Getting Started' on header 
- Brad Heather will work on page next week
- Next hackathon is Aug 14 at 1 pm ET
2) LandCover middleware
- keep image discovery for concurrency

# 07/17/2020
Attendees: Brad, Giannis, Aymen, Heather, Matteo, Shantenu
1) New tiling
2) LandCover middleware
- Brad is working on middleware script with 5 stages
3) Rivers middleware
- In work
4) Hackathon review
- Matteo is developing document for Jupyter notebooks
- Brad is developing document for mock-up of end user instructions

# 07/03/2020
Attendees:  
Heather and Bento meet on simplifying Seals and Penguins parameters.

# 06/19/2020
Attendees: Brad, Giannis, Aymen, Samira
1) Rivers PR
- Giannis will test Seals tiling for Rivers to eliminate gdal calls
2) Other
- Aymen will update middleware to python3
- Brad will work on entk_script for LandCover

# 06/05/2020
Attendees: Brad, Giannis, Aymen, Heather, Shantenu, Matteo, Bento, George, Abdullah
1) Rivers PR
2) Penguins practice hackathon - https://pypi.org/project/iceberg-penguins.search/

# 05/22/2020
No meeting

# 05/08/2020
Attendees: Brad, Giannis, Aymen, Matteo, Shantenu
1) packaging/installation testing/debugging hackathon
- Idea is to have use case teams swap packaging to evaluate usability of documentation and ease of installation.
- Brad to propose possible dates for LandCover and Rivers to work on Penguins/Seals in late June, then LandCover and Rivers swap when their respective packaging is ready.
2) imports in python
- Brad fixed some of the paths and will look at other subdirs to see if there are others to fix before trying to install and run on bridges again.
3) LandCover PR and notebooks
- PR approved
- Helen, Brad, Brian working on Notebooks
4) PEARC paper
- completed copyright transfer
- Brad is working on expanding the paper - send him any ideas or edits
- due Mon, May 18
5) Other
- IWP - Chandi/Ehsan working on tensorflow update
- Gulf Coast - Giannis has pipeline complete.  Needs to evaluate run time. There may be restrictions on bridges if jobs run more than 12 hours.

# 04/24/2020
Attendees: Brad, Giannis, Aymen, Samira
1) Review of all issues/tickets.
- many issues closed, comments added, and pull requests merged
- project page updated
2) Upcoming Rivers and LandCover PRs
- Samira pushed complete pipeline in python, will separate tiling, predicting, mosaicing tasks (3-4 weeks)
- Giannis can move ahead with one-script pipeline
- LandCover pipeline complete, awaiting Helen's approval to issue pull request
- Brad is looking into memory issue for class.py (landcover) on bridges RM-small. Aymen suggests looking at nvprof tool.
3) Finish Penguins packaging  
- Giannis fixed setup.py so rasterio works with numpy
- Aymen will push final commits eliminating visualization today
- Then, Brad will test install, merge with devel, merge with master, and post to pypi
4) Gulf coast - Brad sent Giannis more data for testing
5) IWP - up and running

# 04/10/2020
Attendees: Brad, Giannis, Aymen, Matteo, Samira
1) Tickets
2) Disc quota per user
- got supplement to 15 TB (~12 for ICEBERG)
- will set a soft limit of 1 TB per user to be notified of any large changes
3) Python conversion of Rivers
- CI will move forward with matlab version from devel_samira, while Samira modifies training output to work with python
4) IWP
- Aymen will test with new Bridges solution
5) Penguins packaging interactive session
- removed conda from Brad's .bashrc
- removed unneeded dependancies
- reordered dependencies in setup.py
- there is still some issue with numpy (see commit <a target="_blank" href="https://github.com/iceberg-project/Penguins/commit/cb56a4c9c2bd36acb979c4c01c5850b11e13bc8a">cb56a4c</a>)

# 03/27/2020
Attendees: Aymen, Brad, Giannis, Samira, Shantenu, Matteo, Heather
1) /pylon5 space
- currently 400GB over our 4TB allocation
- Samira has no imagery to work with
- Brad will hassle users to clean up
- Giannis will submit ticket for tips on how to monitor and maintain
2) penguins packaging
- still in work. Brad and Aymen will meet next week.
3) IWP
- There seems to be an intel configuration change on bridges that broke the code. Aymen will submit a ticket.

# 03/13/2020
Attendees: Brad, Giannis, Aymen
1) XSEDE allocation  
- 125K GPU hours on bridges (110 dedicated to ICEBERG)
- 100K GPU hours on comet  
- only 4 TB on /pylon5, we will clean up what is not needed there now and can submit a supplement request if needed.  
2) Reminder that Jetstream will be down this Sunday 3/15 9-12 CDT  
3) Rivers PR  
- Feature/entk_pipeline merged to devel_samira and branch deleted  
- devel_samira not merged yet (will be when we have replaced matlab code)  
4) LandCover PR  
- experiment/classification merged to devel  
- branch not deleted (need to add shapefile step)  
5) IWP
- Aymen will start profiling now that Chandi/Ehsan reviewed output and provided test data
- there may be read/write bottlenecks to watch out for  
- results expected mid-April (4/17)  
6) Penguins release with middleware due Mar 31.
7) Rutgers paper update - due today! Aymen will present at next AHM.
 
# 02/28/2020
Attendees: Brad, Giannis, Aymen, Heather, Shantenu, Matteo
- decided to shift CI meeting back to 3 pm ET.  AHM remains at 1 pm for this semester.
1) Tickets - Rivers PR, LandCover issue #56  
- Waiting on EnTK "tags" issue fix, or can use older version (which works for seals) and test.  
- Brad will use LandCover and Penguins python code to replace matlab.
- Brad will meet with Helen next week. 
2) Penguins integration with the middleware  
- 4D geolocation will also be integrated.  ASIFT and RANSAC are complete. Will check with PGC to see if they code for geolocation and orthorectification.  
3) EarthCube abstract/notebooks  
- Perhaps Landcover or Rivers can attend AHM.
- Will create "tutorial" notebooks based on http://radical-cybertools.github.io/radical-pilot/basic_example.html
4) Containers  
- Users familiar with containers will use them (maybe expect them), but they are not required for functionality or by NSF.
5) Rutgers paper update  
- deadline extended to Mar 13.

# 12/06/2019 F2F at Rutgers

## Agenda
1) XSEDE proposal https://docs.google.com/document/d/10EJpggTwYsgTUZghKzz2Rfnre5KeCrfWuhnTp8K5GQc/edit
2) Penguins/Middleware packaging - final cleanups and posting
3) IWP - dependencies
4) Gulf Coast - possible NSF supplement
5) Rivers - can EnTK/RP script be developed from what we have?
6) 2020 - deadlines, conferences, moves, etc.

## Discussion
1) Calculated core hours and storage needed for each use case
2) Giannis and Brad will finish next week
3) Created new ticket so Aymen can have access to AI-GPU
4) Working errors with Tylar and PGC
5) Need model from Samira asap
6) Invited to submit FGCS paper arising from escience paper. 2-3 other papers planned. PEARC deadline is Jan22.
    Brad is moving to CO, but will be working remotely.


# 11/22/2019

## Agenda
1) XRAC proposal
2) Penguins packaging/middleware
3) Seals pull request
4) IWP - test data and allocation
5) Rivers - xsede ticket and AGU

## Discussion
1) Due Dec 15, draft is <a href="https://docs.google.com/document/d/10EJpggTwYsgTUZghKzz2Rfnre5KeCrfWuhnTp8K5GQc/edit" target="_blank">here</a>. Brad to send to PI teams for input.
2) Check dependencies and inputs. 
3) Check file paths.
4) IWP provided test data. They will submit their own XSEDE proposal.
5) Ticket closed, keras module now includes skimage. Samira will present poster and EarthCube town hall at AGU and meet with possible collaborators.

Other:
LandCover pull request - Giannis to update travis and pylint

# 11/08/2019

## Agenda
1. Rivers (Samira will join call) - XSEDE ticket opened
2. Penguins packaging
3. IWP
4. Gulf Coast - forwarded issue #23 to Matt
5. Seals pull request
6. LandCover - atmcorr spectrum posted, meeting Helen next week to work on classificationTickets

## Discussion
1. Samira opened ticket but gets permission error, will contact XSEDE again.
2. Can use and modify setup.py from Seals.
3. Aymen and Ehsan will meet next week.
4. USF-IMARS should remedy syntax error on their end.
5. Will check with Bento on syntax error and what version dependencies can be removed.
6. We should merge atmcorr updates. Meeting with Helen next week.

Other: confirmed Dec 6 f2f at Rutgers.

# 9/27/2019

## Agenda
1. Tickets
2. Documentation (Readthedocs,wiki, notebooks)
3. Timeline for Rivers release
4. Matt McCarthy - Gulf coast landcover

## Discussion
1. Going through issues
2. Start generating auto documentation from code development. Brad created a branch with notebooks that contain examples on how to use ICEBERG.
3. River is to be released in a month from now.
4. XSEDE proposal to go in October 15th. ICW to be included.
5. Presentation from Matt about the workflow.Next steps:
    - Matt and Tylar send us the github link to their code.
    - Rutgers and Brad create EnTK Ensemble script around code.
    - Test on XSEDE

# 8/02/2019

## Agenda
1. IWP - Chandi, Ehsan, Anna
2. Summary of Samira's visit to Rutgers

## Discussion
Item 1: Bluewaters is the largest machine supporting right now image processing. RADICAL has used Bluewaters but not for image processing. Bluewaters GPUs are pretty old. `gapminder.org` will be replaced by permafrost discovery repository. XSEDE software and hardware environments are different from commercial clouds. ICEBERG appreciates the software and hardware NSF supported supercomputers building blocks to build end to end data analysis pipelines. The analysis pipelines from ICEBERG are somewhat similar. Make sure that the ICEBERG middleware can support the end to end use case and separate the support of the use case from resource allocation. Need to understand the performance of the individual components. High level plan: 1) Get the components integrated and running on Bridges, 2) performance analysis, and 3) find the suitable platform to execute. There is no scaling experiment that allows us to know what are the allocation requirements. Bluewaters wants to move forward for high-res imagery. We can fork IWP repo in ICEBERG and does not change ownership and code control, since we are integrating with ICEBERG. We are concentrated on prediction and not training necessarily. 
Item 2: 

# 7/19/2019

## 
1. Codecov
2. Samira visit 
3. Workshop - XSEDE accounts; who is presenting what
4. Release status

## Discussion
Item 2: Three point meeting: 1) CNN, 2) Git, Linux, Bridges, 3) RADICAL-EnTK pipeline on Bridges. There are 300 images on UCSB, these are not on Bridges.
Item 1: Codecov what is purpose of codecov and how to interpret it.
Item 3: The CI team will be probably the supporting while Brad will be presenting the demos and such. PNGO and PGC are coming to the workshop. ICEBERG requirements and moving forward will be based 
Item 4: We are on time. Aymen should open PR next days.


# 6/21/2019 - FtF @ Rutgers

## Agenda
1. Penguins Use Case
2. Rivers Use Case
3. Workshop resource requirements
4. Use case packaging - First project wide release.
5. Workshop agenda
6. XRAC proposal
7. Tickets

## Discussion
1. Hieu and Aymen met. Aymen is developing RP tools for this use case.
2. Samira, Brad, and Giannis met this week.  Giannis is working on running rivers on bridges.  There is some conflict between keras and python.  Rivers use case also led to discussion of Travis requirements.  What is needed, what is overkill?  We will present at next All-Hands Meeting.
3. Giannis will update requirements and Brad will submit next week.
4. Release decision to be made Aug 1.  Will include at least Middleware and Seals and possibly Penguins. 
5. [Workshop agenda](https://docs.google.com/document/d/1SoBGucr1L2qplHAXfCVOAcpKyutYodbXgJIEA9SR3lE/edit)
6. Giannis to verify the allocation request for ICEBERG and update the proposal. Request 20TB of space initially and expand to 100TB progressively. Due Jul 15.

# 6/07/2019

## Agenda
1. Rivers on bridges
2. Tickets: 
       - CLI config file pull request
       - Penguins pull request
3. Distribution strategy

## Discussion
1. Samira joined the call to clarify the bridges setup. To do:

       - translate tiling from Matlab to python

       - Samira to provide 3 band mosaic code on github and 3 band images on google

   Samira is planning a visit to SBU or Rutgers in July.
2. Config file pull request approved and merged.  Aymen reinstalled Penguins code and it works on bridges.
3. EnTK will be distributed separately from domain codes.  New issue opened to package Seals for pip install.

# 5/24/2019

## Agenda
1. Discussion with PGC.

## Discussion
Tickets: 

# 5/10/2019

## Agenda
1. Tickets
2. Penguins
3. Release readiness
4. XSEDE workshop

## Discussion
3. Ready use case kernels for release are: Seals, and Penguins. Landcover probably will be there, Rivers probably not. 
4. Ask for a Jetstream VM for two weeks.
 
# 4/26/2019

## Agenda
1. Tickets
2. LandCover pull request
3. Virtual environments on bridges
4. XSEDE accounts for Hieu, Helen, Brian
5. New use case "application" process
6. Seawulf access

## Discussion
1. Closed several outstanding Penguin issues. Aymen is reviewing pull request. Also, will publicize the tiling code via the ICEBERG website.
2. Helen did a code walkthrough of the LandCover pull request. Pull request accepted and merged!
3. Create a script that installs everything that we need on Bridges and provide it as an executable. Virtualenv ticket opened.
4. Sent XSEDE portal address to general channel to open accounts.
5. Discussed what is the process for new use cases. From the CI perspective we need a use case document and a SRS document.
6. Document produced by Giannis is sufficient. Shantenu should request the access.
 
# 4/12/2019

## Agenda
1. Tickets and issues
2. RADICAL access to Seawulf
3. Penguins
4. Rivers
5. Any other business

## Discussion

Item 1: Close all tickets from ASIFT use case and reopen then when the use case picks up again. ToDO Aymen.

Item 2: RADICAL can have access to Seawulf, Shantenu should set a proposal. It is a SLURM cluster. We can arrange a meeting with Seawulf support if assistance is needed.

Item 3: Penguins in Bridges by next week.

Item 4: Giannis to give the code a try until next Friday.

Item 5: Workshop around 15-20.

# 3/28/2019

## Agenda
1. Issues and PRs
2. ICEBERG Command
3. Workshop

## Discussion

Item 3: Giannis to do a back in the envelope calculation with the memory consumption of RP and EnTK for 20 users

# 3/15/2019
## Agenda
1. Pull requests from use cases
2. Rivers code on Bridges
3. ASIFT
4. Any other business

## Discussion
1. Cosmetic comments to all use cases.
2. Rivers is almost ready to run on Bridges.
3. There are two PRs open for ASIFT, one from Mike and one from Aymen. These need to be merged after reviews. Aymen works in a image parser and generates a CSV file for the task arguments. A PR will be opened in a week from now.
4. Giannis created a document to define input parameters and expecting response from sites.
5. Possibly create a proposal for workshop users.

# 2/8/2019
## Agenda
1. Seals use case PRs #48 and #44. Discussion on Validation suite.
2. Penguins use case
3. ASIFT 
4. Rivers
5. Testing
6. Other business

## Discussion

Item 3: Mike talked to Dr. Christoffer Heckman. He suggested that the ASIFT implementation results are fed to a neural network to classify when a result is good or not. There is meeting with David Crandall on Monday and Aymen will join the call. There is code for RANSAC filter and tilling preprocessing. 

Item 1: We are waiting Bento's approval for PR #48 that will trigger a release to master. Brad or Bento will followup for issue #17

Item 5: Giannis has developed a document on testing. We will add more code examples and distribute next week. We will use Travis for all other use cases. No code will be pushed to devel branches unless it passes the Travis test. Create a template about all kind of test that we would like to perform for every use case, and clear instructions about Travis. We will have a Q/A session for all use cases regarding the four tests

Item 2: Hieu pushed his code and has a fix1 branch for fixing and breaking out his code.

Item 4: Started pushing the training code in the devel branch of their repo.

# 01/25/2019

## Agenda
1. Seals use case 
2. ASIFT
3. ICEBERG Middleware and User Interface
4. Testing
5. Next Use Cases
6. Next FtF

## Discussion
Item 1: Issue 46 is blocking the release. PR 48 is holding it. There might be a need for new repos for reproducing paper results.

Item 2: The provided dataset contains corrupted images and Aymen obtained a new dataset from Utah university. A stress test with 10k by 10k pixel tiles is being executing. Progress on ASIFT is becoming a serious bottleneck, project PIs should resolve the bottleneck.

Item 3: 1) ICEBERG 1.0 can be command line. It should support NSF HPC and any extra strategic resources. It should support scalable pipelines, and a level automation where these pipelines should land (i.e. the type of resources). Ideally 1.0 should be functional and include an autonomic middleware for resource selection.
2) Do we need an interface like the on ArcGIS or ArcGIS as an interface? Shantenu's suggestion: Start probing the Web interfaces capabilities and see where are we going.

Item 4: Create acceptance test infrastructure to make sure that any development is as up to the standards of the ICEBERG middleware. Developers from the science sides are responsible to produce unit tests for their code.

Items 5: Rivers are working on development and getting up to speed with Linux and XSEDE. Landcover has no new development since the team is in the field.

Item 6: Next FtF should be in the second week of Feb. Probably Feb 22nd.

# 01/11/2019

## Agenda
1) Rivers Use Case
2) Seals Validation Suit
2) ASIFT CPU-GPU comparison
3) ICEBERG middleware discussion
4) Testing
5) Next use cases

## Discussion
Item 1: Discussed how to connect to XSEDE and Bridges with Enbo and Samira (Rivers). How to setup the environment and how to execute something small.
Item 2: As soon as Bento says okay with the output, merge PR #44

# 12/14/2018

## Agenda
1) Seal Use case Milestone
2) XRAC proposal
3) Testing and continuous integration
4) April Release
5) Landcover

## Discussion
Item 1: Data transfer is starting on Monday. Seawolf will be shutdown from December 24. The milestone is moved 3 weeks ahead. ToDos: Get the whole dataset on Bridges (Brad). Make sure memory consumption and process launching is not an issue on Bridges (Giannis).

Item 2: Try to have all the input from next week, so that Giannis can finalize the text

Item 3: Introduced testing concepts and Travis. Programmers from each site should try to participate during the CI meetings. Giannis should send documentation and examples for testing.

Item 4: Try to come up with an ICEBERG middleware and try to include Seals, Penguins, Atmospheric correction, and other preprocessing modules. We want to see whether ASIFT can be included.

Item 5: Got an update for development phase.

# 11/30/2018

## Agenda
1) Seal Use case Milestone progress
2) ASIFT Use case Milestone progress
3) XRAC proposal for ICEBERG
4) December 7th FtF

## Discussion
Item 1: We expect a pull request latest on Tuesday for the kernels to be in sync with devel. New models are created, expect them in 4-5 days. Data are moving to Bridges.
Item 2: Brad will contact Mike. Try to find a way to speed up this use case. The same with Rivers use case
Item 3: Use case paragraphs will be filled. Domain science teams will provide us with some computation estimates. CI team should change those to resource requests.
Item 4: Start thinking for 3 three day workshop during 2019. 


# 11/16/2018

## Agenda
1) XSEDE supplement
2) performance and scaling for website
3) use case tickets
4) other business

## Discussion
Item 1: Giannis and Shantanu will create the supplement. Brad has to create the Globus and move the data to Bridges
Item 2: Matteo suggested to add a scaling plot of the kernel that Bento is using.
Item 3: Bento has a new kernel that will be incorporated in the pipeline. Start a preliminary discussion for Landcover use case pipeline and iterate in the use case document.
Item 4: Brad had a meeting with the website developers and they started adding content to the website.


# 11/2/2018

## Agenda
1) Tickets
2) Milestone Progress
3) Codacy
4) Any other business

## Discussion
Item 1: Giannis is responsible for Seals #34. ASIFT Repo is going to be restructured as soon as Mike commits code for Phase 2.
Item 2: Seals and ASIFT milestone projection is still valid.
Item 3: Send email to PSC for zoom meeting. 
Item 4: Remove Codacy from Use case repos. Giannis will try to find a Github hook or similar service for code cover.
Item 5: Prepare Landcover and River's use case for next Friday.

# 10/19/2018

## Agenda
1) Validation Suites for all use cases: Discuss what the input/output might be.
2) SRS documents. As per Heather’s request let’s try to have a version 1 of the Seals use case and then find the common parts between use cases.
3) Tickets from use cases
4) Any other business

## Discussion
Item 1: There is an access point to Google Drive with the input and output

Item 2: Finalized the Seals use case SRS document.

Item 3: Discussed the tickets on Seals, and ASIFT based on the milestones:
   - [Seals Milestone Issues](https://github.com/iceberg-project/Seals/milestone/1)
   - [ASIFT Milestone Issues](https://github.com/iceberg-project/ASIFT/milestone/1)

Item 4: Discussed LandCover use case: 1) Brad send a Pipeline figure in the CI mailing list. 2) The whole dataset is about 100TB with 30k images 3) Open a ticket with XSEDE about data policy for 100TB
