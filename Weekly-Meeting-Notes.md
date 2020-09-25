# Weekly PaNOSC WP5 VTC: Fridays at 1pm on [esrf.vidyocloud.com/join/q0zkRjp3zk](https://esrf.vidyocloud.com/join/q0zkRjp3zk)
## 2020-09-25
### Carsten
* almost done with basic API documentation for libpyvinyl
### Mads
* straightened out missing reqs in mcstas docker image
* will test the new image today
* discovered pygments needs to be in 2.6.1
### Juncheng
* simex release: v0.5.0-alpha is tagged
* documentation needs to be on gh-pages, for now have to build manually and push to gh-pages branch
* demo notebook from 18M review updated
* new demo for spi

### Dan
* still problems with MKL
* will get some working version today

### Aljosa
* will not finish validator widget
* IO widgets are finished
* integrated into vuo version of oasys
* will fill in details into MS5.2 report
* improve oasys documentation

## 2020-09-24
### Carsten
* reviewed raytracing extension
* more discussion needed, shervin, mads, andrea, aljosa will schedule a meeting
* libpyvinyl now available on pypi
* will add documentation for libpyvinyl
* will review MS5.2 report draft
### Juncheng
* simex prerelease 0.5
* dan helped build a new docker image
* make one base layer image and on top of that customized images for specific (hpc) systems
* will try to add documentatian to libpyvinyl
* will prepare demo notebook
* should include jupyter for testing images
## Dan
* will assist Juncheng to get docker and demo notebooks up and running
### Mads
* cntd documentation
### Shervin
* tried to pull docker image
* updated instructions for local installations
* works well with conda but not without (mpi4py)
* changes in readme should go into simex release
## 2020-09-23
### Carsten
* meeting with aljosa
* fixes to pyvinyl
* will rename pyvinyl to libpyvinyl
* will review x-raytracing openpmd extension
* make pypi package

### Juncheng
* fixed sdf issue in TNSACalculator
* merged all fixes to develop
* will fix sdf cmake file in forked sdf repo

### Mads
* updated mcstasscript to support mcxtrace
* needs more documentation
* ILL-ESS user meeting: andy will give talk today, link will be 
* will update milestone report
* consider pyvinyl as possible interface to mcstas

### Aljosa
* will finish two widgets today
* will start on validator widget that displays beam properties
* Heard that RIs ran out of funds. 
* ESRF works on hdf5 viewer, same as h5nuvola.


## 2020-09-22
### Carsten
* PR to ocelot to fix observed test failure in simex tests
* successfully tested xmdyn and xcsit calculators
### Juncheng
* observed some problems in reading geom files in 
* merge simex forks into simex dev
* will try to fix TNSA Calculator (sdf)
### Mads
* renaming mcstas script
* testing mcxtrace
* setup pyvynil for pypi and add as dependency
* name suggestion for pypi package?
* should take shervin into account
### Aljosa
* started on openpmd widget but needs to talk to manuel: py3.8 has problems with shadow3
* modified existing widgets but not tested
### 
### AoB
* informal "virtual coffee meeting" at 3pm in the same zoom
## 2020-09-21
### Carsten
* patch genesis/ocelot
* work on pyvinyl this week and if time permits on the source |+ prop notebook
### Juncheng
* cleanup and demo notebooks
### Mads
* continue work on MS5.2: added sections on pyvinyl
* will try to make a pyvinyl dependend version of mcstasscript
### aljosa
* needs some discussion with luca rebuffi
* some tweaks needed to automatically update docker images from pypi
* will start on oasys as a service
    * openpmd io update
    * integration of services currently only possible in VUO
    * meet carsten at 8pm in our zoom room


## 2020-09-18 (Day 5 of the 2nd sprint)
### Carsten
* fixing tests for non-public backengines
### juncheng
* works on several remaining simex issues to be fixed 
### mads
* draft for ms5.2 report
* juncheng will move the draft to overleaf
### dan 
* pushed simex docker image: https://hub.docker.com/r/cloudbusting/simex-cloudbusting 
* mcstas/mcstasscript: https://hub.docker.com/repository/docker/cloudbusting/mcstasscript-cloudbusting 
* oasys: to be done today
* jupyter hub: can't get the persistent storage on desy openstack
### aljosa
* finished the two features
* docker images for oasys are available
* new image with new features available next week

### Plan for next week
* prepare demos, if possible on the jupyter hub instance with new docker images.
 
## 2020-09-17 (Day 4 of the 2nd sprint)
### Carsten
* fixed tests, will continue with missing backengines

### juncheng
* fixed mpi issues
* distributed remaining issues between carsten and juncheng (in issue #43)

### dan
* reduced mcstas docker image size by ~1GB
* has a openshift instance at desy now on egi test cloud

### mads
* made demo for jupyter hub, video. data not published yet
* wants to read up on jupyter hub deployment
* will draft M5.2 report

## 2020-09-16 (Day 3 of the 2nd sprint)
### shervin
* installed simex
* some changes to build system in PR:
    * downgrade cmake to 3.11
    * gapd not installed by default 
    * will look into making a docker image, dan can help

### carsten
* crystfel updated
* will implement one more feature in gauss photon source

### juncheng
* cleaned up all branches
* will fix tests (locally bec. travis above size limit)
* clean up in readme and install notes

### aljosa
* will finish two major wiser features today (focus find, focus sweep)
* will have release ready by friday
* pack wiser with oasys and rafec into docker container
    -> can then deploy all services through docker!!!

### mads
* looking into docker recent developments: howto combining docker images
* can make template of combined docker images

## 2020-09-15 (Day 2 of the 2nd sprint)
### Carsten
* removed branches from simex
* recommends to use develop branch for test installations (e.g. shervin)

### Shervin
* fights with installing simex, will try again with develop branch
* waits for mcstas script to be released

### Juncheng
* cleaned up branches
* will not merge gapd branch, still in development
* plans to test example scripts
* will assist Shervin

### Mads
* prepares mcstas script release
* serialization (string representation)  needed more work
* Carsten recommends using a standardized data format (eg json) for storing the serialized version.
* release is on pip
* will demo on ess jupyter hub


## 2020-09-14 (2nd sprint starts)
* We start with the tasks on D5.2 
* Shervin can start working on the metarepo
* Dan will help getting it to work on a cloud instance.

## 2020-09-11
* Carsten presents the tasks for next sprint: https://github.com/PaNOSC-ViNYL/ViNYL-project/projects/9
* The sprint starts on Sept. 14
* Daily scrum meeting at 9 on https://esrf.zoom.us/j/94346701995?pwd=S215aTd2T2l2Rk9USlVqQ1NXMEJzUT09

## 2020-09-04

### Juncheng
* working on the SimEx documentation

### Carsten 
* working on the propagation notebook
* next week will prepare the sprint and present the tasks.

### Mads
* works on the notebook for WP8

### Mousumi
* Check SimEx examples
* Prepare DFT simulation for the sprint

### Zsolt
* his organization changed, thus needed discussions with Carsten about
his work arrangement.

### Aljosa
* considering about sprint tasks
* OASYS WISER will be released soon.


### Shervin
* Data acquisition server for McStats from simulation 
* Thinking about how to allow the user to select sample though the server interface
* working on openPMD McStats
* MongoDB to store McStats data

### Dan
* shared links for jupyter HDF viewer http://h5.apps.okd1.ceric.fedcloud.eu/#

## 2020-08-28
### Carsten 
* Juncheng figured out issue with WPG in Simex

### Mads
* fixed openmpd read issue, now need parallel IO
* works on tutorial notebook for wp8, 2nd notebook needed: carsten suggests wpg notebook, wip.

### Dan
* openshift cluster up
* met aljosa to discuss various

## 2020-08-28
### Carsten 
* Juncheng figured out issue with WPG in Simex

### Mads
* fixed openmpd read issue, now need parallel IO
* works on tutorial notebook for wp8, 2nd notebook needed: carsten suggests wpg notebook, wip.

### Dan
* openshift cluster up
* met aljosa to discuss various

### Thomas
* would like to see simex in e-learning platform, jupyter could work.
* security issues: arbitrary c code executable?

### Aljosa
* wiser release in spie conference. very good feedback. list of bugs received
* chat with andrea about what to do in sprint
    * manolo started on openmpd widgets, copys from aljosa's last sprint devs
    * validator
    * viewer for h5nuvola for openpmd (?)

### Andrea
* issue with VE

### Shervin
* recuperated openpmd module for mcstas, almost finished.
* MPI feature not obvious, maybe sth. for the sprint. 
* File size doubles (hdf5 backend), mpcl still needed for temporary results. maybe adios better
* probably conversion tool more suitable

### AoB
* Ideas for tasks and stories for the next sprint, please collect on https://github.com/PaNOSC-ViNYL/ViNYL-project/projects/9




## 2020-08-21
### Juncheng
* no presentation since content mostly known
* documentation errors

### Dan
* openshift running on desy egi instance
* can deploy to portal, add apps so partner can use them

### Mads
* openpmd i/o component
* can write
* expanded shervin's work to read into mcstas
* issue in writing: only 1st chunk is written, debugging

### Aljosa
* wiser release, talked to manolo about shadow i/o with openpmd. widget exists

### Next sprint:
* most votes for 14-25 september, shervin's vote still missing

## 2020-08-07
### Carsten
    * Example notebook how to use wpg calculators
    * Checked API refman
### Juncheng
    * RTD look for simex manual
    * separated manual into sections
    * problems to build refman -> need to have full simex library importable
    * will make a doodle regarding 2nd sprint in september
### Dan
    * working on installing oasys ond desy's egi cloud server, WIP. Offers help for installing simex on the same platform

## 2020-07-31

## 2020-06-22
### Carsten
    * review meeting, generally positive feedback, suggestion to integrate more
      with other eosc cluster projects (eosc-life, ...)
    * on vacation from july 6.
### Mads
    * detector systems: prototype running, will demo next week
    * requests to prioritize the gh issues and provide more details.
### Juncheng
    * list of documentation needed modules
        - needs help building docs locally, carsten answered
    * spie meeting abstract -> will be online, talks available online
### Aljosa
    * wiser development, went deep into code
    * ? contact to manolo: 
    * discussion on prt openpmd: beamphysics extension close but not the same
       - will prepare presentation and then meet with lume people to discuss
         steps fw
### Andrea: 
    * nothing to report
    * will think about possible involvement with repo2docker tasks.
### Shervin:
        - busy with mcpl to openpmd-api
        - openpmd component in mcstas: c++ vs. c ?
        - wednesday meeting on cameo py api.

## 2020-06-15

### Carsten:
    * Preparing for review meeting.

### Mousumi:
    * DFT simulation for neutron. 
    * Check the DFT simulation parameters.

### Juncheng E:
    * Listed the modules needed to be documented for SimEx last week.
    * Will work on SimEx documentations this week.

### Mads
    * Read through the GitHub issue, it's not detailed enough. 
    * Working on testing system for MacStas script.
    * Next project: 3D detectors in MacStas.
    * Could we have a Prioritizing list for the issue?

### Shervin
    * Went through the github issue, to include openPMD in neutron scattering.
    * Failed to understand openPMD API, try to work on it slowly.
 
### Andrea
    * Has been following community development of HL7 standard, a standard used in medical records. If I learn anything is that standards are usually chosen by few, accepted by some, forced on many. In HL7 case study, "few" = hardware sellers.

## 2020-06-08
### Carsten
    * feedback from the 18M review rehearsal: very positive, need to work a bit
      on the tutorial (w/ juncheng)
    * close to enable installation of simex in conda environment

### Juncheng:
    * worked on demo for wp4/wp5
    * will continue on list of modules for documentation
### Mads
    * type checking progressing
    * example library has many type errors
    * add integration test
    * proper review going on

### Aljosa
    * wiser: v1.0 postponed by some weeks
    * works on example work spaces for elettra
    * busy with ceric internal stuff due to politics
### Mousumi
    * office reopened, will return to panosc work soon.
### Zsolt
    * carsten needs to add dataset to zenodo
    * change input file in notebook
    * recommends to have another sprint
    * eli alps hired another person -> mostly for wp8
        - finished master thesis
### shervin
    * worked out first version for simulation server
    * wanted to include mongo cpp api despite insufficient documentation
    * started to look at wavefront, needs information on openpmd-wavefront
      extension
    * working on demo on simulation service


## 2020-05-27 PMC meeting
    
## 2020-05-25
### Juncheng
- worked on 18M report
- worked on demo for review meeting
- error in travis build from tnsa ion interaction test
- intensity_dump  function ready to be merged -> carsten

### carsten
- work on installation instructions for simex

### Andrea
- can look into simex installation with egi service on desy cloud infrastructure
- carsten to send links to andrea

## 2020-05-18 Extraordinary meeting w/ LUME



## 2020-05-18
## Cloud services
- Can use prototype eosc-pan-jhub.desy.de
- need egi aai account: aai.egi.eu

## Tasks for D5.2
- Carsten presented new tasks: https://github.com/PaNOSC-ViNYL/ViNYL-project/projects/8
- Assignees should review their tasks, write comments/question/ideas into the
  issue
- Will coordinate next meeting
- No formal sprint at this time, maybe when mads has returned from vacation
- Carsten will need more material for 18M report and review meeting from all sites, stay alert.

## Carsten
    - Meetings
    - Reporting due soon
    - fixed pyviynyl dump issue
## Juncheng
    - hydrated molecules
    - will do planning of assigned tasks and coordination
## Aljosa
- WISER development, getting ready for release for SPIE conference (testing)
    - Adapting oasys for wavefront objects
## Shervin
- Working on simulation server for ILL
- API linking GUI to server
- Merge with jupyter notebook workflow
- Looking into simex to see how can be used

## Zsolt
- Made change as requested per PR
- juncheng will assist in fixing travis CI complaints

## 2020-05-11
**Participants**
## M. Schuh: DESY provides resources for EGI, containerization.
- 200 cores in cloud project, panosc can consume 1e6 CPU hours.
- registration: umbrella for aai. currently: egi check in.
    - need to get in touch with guseppe la rocca.
- software provision: max-jhub. in testing: jhub, user prompted for profile. can
-  aai.egi.eu
- login to cloud: confluence pages with wp4. can then launch jhub, uses
  openconnect (?).
- set up VM with jupyter hub or docker.
## Mads
- on two weeks vacation after tomorrow, implemented type safety in
  mcstas-script
## Juncheng
-  added random noise, custom panels for sfx demo, will polish demo
  this week. tried to run emc, DA hard to run.
## Shervin
- chat with mads about serialization of parameter object of mcstas
  script. should have database with all metadata that lead to result -> two
collections. parameter tagging links to simulation blocks, cakce intermediate
results. parameters should be grouped, Identify changes in earlier blocks.
serialization into json. tries c++ api for mongo.
## Zsolt
- nothing to report


## Upcoming reviews:
- Need to draft review until June 1st:  
    - List of dissemination activities
        - event title, event type, title/type of contribution, number of
          participants (not panosc internal meetings).
- Need a 15 min summary presentation of WP5 activities until June 1st
    - every WP5 collaborator to submit 2-3 slides.
    
## 2020-03-31
**Participants**
    - Juncheng E
    - Carsten FG
    - Mads Bertelsen
    - Aljosa Haffner
    - Mousumi Upadhyay-Kahaly
    - Paolo Muti
    - Shervin Nourbaksh
    - Andrea Lorenzen (?)

#### Introduction Shervin (ILL)
    - HE Physics
    - Detectors, DA (procesing, reducing)
    - Higgs research
    - broad software skills
    - experience in simulations (CMS) on data analysis side

### Introduction Andrea
    - Postponed due to sound issues

### Discussion on workshop format
    - suggestion on sprint taken up positively
    - Paolo: should still postpone the workshop
    - Carsten presents tasks for the workshop

### AoB:
    - next meeting: April 7, 1pm
    - presentation by Shervin
    - introduction Andrea

## 2020-03-02
**Participants**
    - Juncheng E
    - Carsten FG
    - Mads Bertelsen
    - Aljosa Haffner
### Workshop
    * New date is April 23,24
    * Can connect remotely if travel issues (corona pandemic)
    * ESS: all travel must be authorized
    * Aljosa: OK for now

### Updates from Sites
    * Carsten: Getting simex back on track
    * Juncheng: Example study for lysozyme. SPB data available. Public? Not sure
    * ESS may do the same for NScattering off Lysozyme
    * Aljosa: Oasys available as webservice (RDesktop like), will demo on
      workshop
    * Mads: Windows support for McStasScript. 

### Simex related:
    * Carsten will keep fixing simex 
    * Juncheng will help preparing the workshop (assign tasks to people).

## 2020-02-17  
**Participants**
    - Carsten Fortmann-Grote (EuXFEL)
    - Juncheng E (EuXFEL)
### WP5 workshop organization
    - Carsten has conflicting events at MPI, have to find a new date.
    - Will try April 23/24 plus some other suggestion in May -> JE: Make new
      doodle

## 2020-02-13
**Participants**
    - Carsten Fortmann-Grote
    - Mads Bertelsen 
    - Juncheng E
    - Zsolt Lech
    - Mousumi  Upadhyay Kahaly 

### API Design
    - Mads presents possible strategies for adopting the API requirements in
      McStas/McStasScript. Details at https://github.com/PaNOSC-ViNYL/ViNYL-project/blob/master/Docs/Reports/TDR/API/McStas_integration.md
    -> Carsten's first reaction is to go with the 3rd alternative. To be confirmed after more careful analysis.
    - Question is discussed how API design should be aligned with WP6 (and other
      WPs). No conclusion, should be kept in mind.

### Workshop
    - Need to provide more detailled task description to Zsolt and Mousumi

### Update from ELI-ALPS
    - Zsolt works on coupling EPOCH to McStas via openpmd, WIP (openpmd not yet supported by McStas, use ASCII)
    - Mousumi can provide simulation data from DFT for SIMEX/ViNYL simulations.
        - Need more information on ASE

### openpmd standard
    - The beamphysics standard extension has adopted neutron raytracing in line
      with our extension. Need to check for photon raytracing -> Aljosa.

## 2020-01-20
### API
    - Carsten presents draft requirements for the APIs. Details at https://github.com/PaNOSC-ViNYL/ViNYL-project/blob/master/Docs/Reports/TDR/API/specifications.md and https://github.com/PaNOSC-ViNYL/ViNYL-project/blob/master/Docs/Reports/TDR/API/CFG_WP5-VTC_20200120.pdf
    - Asked Mads to provide a similar presentation from the  McStas perspective
      in next VTC.
### Workshop
    - Date is set for April 2 and 3
    - External participants: Robert Rosca (WP4), Erik Knudsen (?)
    - Indico site is up and running
### openpmd extensions
    - Will make pull requests to upstream, start with MD (Juncheng)
### API
    - Tasks created, more details from Carsten will follow, people assigned.
### SIMEX
    - Currently many installation issues -> TODO Carsten


## 2019-10-14
**Participants**
   - Carsten Fortmann-Grote (EuXFEL)
   - Aljosa Haffner (CERIC-ERIC)
   - Juncheng E (EuXFEL)
   - Andy Goetz (ESRF)

### Deliverable 5.1
   - Aljosa has a draft for photon raytracing, pull request created
      - Carsten will review
   - Carsten plans to merge wavefront and raytracing standards, prototype exists in simex. Aljosa mentions that in oasys, this is done by XOPPY, taking wavefronts from SRW.
   - Juncheng is finalizing MD standard extension.
       - Observes performance issues because many particle types to go into separate datagroups in openpmd-hdf5 file.
       - Should scale with Zmax^4*Natom, every charge state and electronic configuration define a new particle species.
       - not a problem for now, but may become forbidding in large systems simulation
       - in that case, must consider in-memory passing of data, anyway.
   - Carsten will present standard and IO tools for the wavefront standard next meeting.
   - Juncheng will start writing the deliverable report. Template available on panosc google drive wp9. *Please derive a latex template and use overleaf for collaborative writing.*

### AoB
   - Andy inquires about speakers for WP5 overview talk at the annual meeting. JC will go and give the talk. Micha Bussmann is also invited but has not decided whether presenting or not.
   - JC tried to connect to the WP8 online meeting last week but missed. Meeting took place as reported in PMC meeting.
   - JC tasked to organize face-to-face Wp5 meeting in Hamburg in Q1 2020. Invite 1 or 2 reps from WP4 and 8.
   - Next meeting on Oct.21 1pm.
    

## 2019-10-07
**Participants**

   - Carsten Fortmann-Grote (EuXFEL)
   - Aljosa Haffner (CERIC-ERIC)
   - Mads Bertelsen (ESS)
   - Thomas Rod (ESS)
   - Mousumi Upadhyay Kahaly (ELI)
   - Zsolt Lech (ELI)

### Deliverable 5.1
    - Carsten gives feedback to Aljosa regarding possible hierarchy for the
      photon ray-tracing domain extension:
        data/
             1/
               particles/
                         rays/
                              0/
                                position/
                                         x
                                         y
                                         z
                                velocity/
                                         x
                                         y
                                         z
                                ...
                              1/
                                ...

     only one timepoint necessary here since no explicit time dependance

### Report from partner RIs
#### ESS
    - Mads has drafted a domain extension for neutron raytracing. Here time has
      to be taken into account
    - Carsten will review the code and provide feedback via github.

#### XFEL
    - Domain extensions for MD and wavefront propagation are ready for the
      report, final touches required to make it work with the openpmd API.
        - There is only one API, should recognize the required and optional data
          by specifing the domain extension through the API. Not one API per
domain.

#### ELI
    - Mousumi has looked into requirements for the NOMAD database
        - accepts output from QuantumEspress
        - will develop python tools to convert to/from openpmd
    - Zsolt is about to run a neutron source PIC simulation and converter to
      openpmd that will allow feeding the data to McStas/neutron raytracing.

### AoB
    - Thomas inquires about attendance to the annual meeting. All but Carsten
      will be present.
    - Thomas suggests to have a separate workpackage meeting (possibly invite relevant other WP representatives). Carsten will discuss with Juncheng.
    - Next VTC on October 14

### Reports from partner RIs
#### ESS

## 2019-09-16
**Participants**

   - Juncheng E (EuXFEL)
   - Carsten Fortmann-Grote (EuXFEL)
   - Aljosa Haffner (CERIC-ERIC)
   - Mads Bertelsen (ESS)
   - Thomas Rod (ESS)
   - Mousumi Upadhyay Kahaly (ELI)

### Reports from partner RIs
#### ESS
    - Mads reports about his last development sprint, mainly code base review
      for McStas
    - Thomas reports from the EXPANDS meeting in Hamburg
        - there's no simulation workpackage like ours
        - strong interest to collaborate and utilize WP5 services in their
          e-learning platform
        - there is a e-learning platform workpackage, lead mostly by
          PR people, not so technically oriented like panosc's WP8.

#### EUXFEL
    - Juncheng reports on progress on the openpmd extension for MD:
        - A draft is ready, see https://github.com/ejcjason/MDDomainExtension
        - next step is to add documentation
        - Carsten to provide review comments
        - prototype for IO also in progress


    - Carsten presents a breakdown of tasks for the upcoming deliverable D5.1.
      See https://github.com/PaNOSC-ViNYL/ViNYL-project/issues/19
    - Carsten reports on progress on the wavefront domain extensions for
      openpmd.

#### ESS
    - Mousumi works on a project on laser damage to structured surfaces with DFT
      codes.
    - Zsolt develops tools to connect PIC output to McStas neutron raytracing,
      will study the dependence of the beam quality on the heavy water nozzle.
    - Mousumi uses various DFT codes (VASP, QuantumEspresso, Octopus)
        - will look into requirements for the NOMAD database and corresponding
          conversion tools to develop in WP5

#### CERIC-ERIC
    - Oasys is now available to remote users either via rdp or plain ssh and
      display forwarding
    - Will approach Jamie Hall re. VISA software as RDP solution for HPC
      platforms at the Panosc annual meeting.
    - Where to host the service is not decided

### AoB
    - Juncheng mentions the LUME simulation platform under development at LCLS
      (lead by Paul Fuoss). They focus more on e beam parameters and beam
quality, could join SIMEX as downstream simulator. Also use openpmd as metadata
standard

## 2019-09-02
**Participants**

   - Juncheng E (EuXFEL)
   - Carsten Fortmann-Grote (EuXFEL)
   - Aljosa Haffner (CERIC-ERIC)
   - Mads Bertelsen (ESS)
   - Thomas Rod (ESS)

### Updates from partner RIs
#### EuXFEL
   - Juncheng reports on recent visit to HZDR:
       - talked to Michael Bussmann about involvement in WP5, he would be happy to contribute
       - Will suggest to invite him to annual meeting to present openPMD
   - works on openPMD extension for MD data, will have draft next week

### ESS
   - Mads reports about being added to a SCRUM team
   - work on McStas python API is progressing
   - will present work at ICANS conference

### CERIC-ERIC (ELETTRA)
   - Aljosa is about to merge the GUI version of WISE into the git repo
   - will use numba for just-in-time compilation
   - It was clarified that we pursue a RDP-like solution to expose OASYS as a web service, not a web (browser) based solution
   - this is considered a useful feature at ELETTRA

### TODOs
   - Carsten reports on outstanding items as per project management council:
       - KPIs: Everybody should draft KPIs for their contributions, to be discussed in the next meetings
       - Financial reporting: To be done by one person per partner RI
       - Intermediate milestones: We shall define intermediate milestones for the periods of more than 4 months without a project milestone or deliverable. Carsten is working on this.

## 2019-08-19
**Participants**
   - Juncheng E (EuXFEL)
   - Carsten Fortmann-Grote (EuXFEL)
   - Aljosa Haffner (CERIC-ERIC)
   - Andy Goetz (ESRF)
   - Mads Bertelsen (ESS)
   - Thomas Rod (ESS)

### Reports from partner RIs
#### XFEL
   - Juncheng is working on a openpmd domain extension
     - Is in contact with core developers, will meet some in Dresden when
       travelling there next month.
#### ESS
   - Work on McStas API is progressing
   - now installable from pypi
   - Awaiting guidelines and experiences from implementing openpmd in simex
     before doing so in McStas

#### CERIC
   - Implementing deformable mirrors in oasys
   - Work on wise program for wavefront propagation is progressing
   - Openpmd seems good canditate for wise metadata standard
   - Currently facing the issue that wise version in use at ELETTRA has diverged
     from the public github hosted version, need to merge both to enable
collaborative development.
   - Should contact Jamie Hall at ILL to discuss access to oasys through VISA
     remote desktop solution.
   - A. will attend Oasys workshop in US.

#### Panosc management board
   - Announces HDF5 workshop next month at ESRF, organized by hdf working group
   - expands workshop next month in Hamburg (Carsten or Juncheng should attend)
   - Annual meeting in November (Carsten will try to make it.)

### Discussion/suggestions
   - Name showcase examples to simulate with panosc
   - Annual meeting:
       - Thomas suggests to avoid parallel sessions so cross-wp meetings
are possible
       - suggest to have joint wp5/wp8 session
       - Nicoletta (Communications WP) asks to check listing of software development projects on website.

## 2019-07-22
**Participants:**

    - Juncheng E (EuXFEL)
    - Mads Bertelsen (ESS)
    - Zsolt Lech (ELI-ALPS)
    - Carsten Fortmann-Grote (EuXFEL)

### Reports from partner RIs

#### ESS
    - Mads reports on the European Neutron Science Conference where he presented
      his work on McStas and received many valuable comments which he will take
      into account in his work over the next time
    - One activity is to make McStasScript installable via pip

#### EuXFEL
    - new hire Juncheng E started on July 15th, will continue the dev. and
      maintenance of simex
    - Carsten reports on efforts to make simex usable as a binder service with
      repo2binder. Difficulties are in resolving all backengine's dependencies,
      e.g. mkl. mkl via conda leads to runtime exceptions in the wavefront propagation
      module
    - Carsten invites all to review the wp5 relevant sections of the panosc
      website (see Andy's comments from last vtc).

#### ELI-ALPS
    - Zsolt reports on progress in writing a converter for EPOCH output to
      McStas input, prototype is ready for application
        - Carsten comments that a conversion to/from openpmd would also be
          desirable (in view of D5.1, T5.1)

### AoB
    - Next VTC scheduled for August 12 at 1 pm (Carsten not available on Aug. 5)

## 2019-07-08

**Participants:**

    - Carsten (EuXFEL)

    - Aljosa (CERIC-ERIC)

    - Andy (ESRF)

### Reports from partner RIs

#### CERIC-ERIC (Aljosa)

    - Work on WISE progressing

    - Optimizing the code after rewriting it in python (previously IDL)

    - Had discussion about coupling WISE to SIMEX

        - Should coordinate with dev. of openpmd domain extensions (Carsten)

    - No work planned on COMSYL so far

#### EuXFEL (Carsten)

    - Breakdown of Task 5.1 and Deliverable 5.1 for SIMEX → [github.com/eucall-software/simex_platform/issues/171](https://github.com/eucall-software/simex_platform/issues/171) (WIP)

    - Working on a “repo2binder” script to enable simex-as-a-service on binder.

        - DESY/XFEL considers installing a binderhub instance, this would make a good test case

    - Hiring: Juncheng E will start on July 16th

    - Suggestions from Andy:

        - Consider making minimal addition to openpmd hdfs which would make them nexus compatible

        - Identify and contact potetial users

        - Review WP5 section of panosc website

        - Contact Manolo in regular intervals to coordinate work on oasys

### AoB:

    - Next VTC is scheduled for July 22.

## 2019-06-24

### Reports from partner RIs

#### ESS (Mads)

    - Development of McStas-Script

        - now ready to be used in production simulations

        - design principles: SIMEX as template, added more direct access to components

        - compatible with mcstas version 2.5 (latest)

#### ELI (Zsolt, Mousumi: both at ELI-ALPS)

    - Zsolt and Mousumi introduce themselves as this is their first participation in this meeting.

    - Zsolt explains the high power laser based neutron source and how to simulate this with PIC and McStas. He uses the EPOCH code (PIC). EPOCH writes into .stf files which can be converted to hdf.

        - This is a suitable use case for adaptation of openpmd as the default metadata standard on hdf5 backend.

        - Neutrons have ~2.5 MeV energy and are emitted isotropically.

        - At higher energies, more directed beams possible.

    - Mousumi has experience in DFT simulations of light-matter (optical laser) interaction.

    - Currently, ELI-ALPS is preparing for the ATTO2019 conference, hence not much activities for PaNOSC.

#### CERIC-ERIC (Aljosa Hafner @ ELETTRA)

    - Aljosa introduces himself

    - He has experience in neutron scattering simulations at ILL

    - will work on OASYS

        - x-ray optics simulation framework

        - contains ray-tracing and wavepropagation

        - Aljosa’s main task is the development of the wavepropagation (WISE2)

    - Ideas about how to turn OASYS into a web service are investigated.

        - KNIME is mentioned as a similar canvas based workflow engine, which can possibly be utilized for OASYS.

#### EUXFEL (Carsten):

    - Carsten reports on progress in adopting openPMD as common data and metadata standard for simulation data.

    - openPMD will be adopted first in SIMEX to define prototype domain extensions.

    - This experience shall then be used in other simulation projects

    - Carsten asks partners to install and test SIMEX on their HPC systems to gather more use cases and experience and to debug installation and execution issues.

### AOB: Next VTC is scheduled for July 8 at 1pm

## 2019-05-27

### Update from wp5 partners

#### ESS (M. Bertelsen)

    - Mads reports on McStas interface update

    - now usable for jupyter

    - documentation available

#### EuXFEL (Carsten)

    - Carsten is employed at EuXFEL on a 10% part time contract.

    - Will coordinate WP5 activities and lead the WP time permits.

#### ESRF (Manuel Sanchez-Rio)

Manuel is not able to join the meeting but sent a report by email, quoted here: A software engineer, Thibault Vallois was hired at ESRF with PaNOSC funds. He started on February 4th 2019. He started working on the first item in the list of tasks related to Oasys: the preparation of the Windows version. On February 28th he announcing his intention of not continuing after the completion of the probation period. So he quit on March 1st.

I had to continue this work on my own, and I managed to have the windows version of Oasys in due time (May 2019).

There is no decision taken of how to proceed now, if recruiting another engineer now or wait a bit. In any case the working plan is changed because of lack of manpower and my imminent departure on sabbatical. Unfortunately, all the Oasys developments in the PaNOSC context are put in stand-by.

We have organised the First Oasys School at ESRF (14-16 May 2019) counting with the support of PaNOSC. A report draft will be shared with PaNOSC soon. The material of the course is available here: [github.com/oasys-kit/oasys_school](https://github.com/oasys-kit/oasys_school)

#### PaNOSC management (Andy)

    - Andy noted from the discussion that WP5 will indeed produce data and that the data management plan will have to be updated accordingly.
