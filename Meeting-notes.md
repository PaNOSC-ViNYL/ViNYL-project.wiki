# Biweekly PaNOSC WP5 VTC: Mondays at 1pm on [esrf.vidyocloud.com/join/q0zkRjp3zk](https://esrf.vidyocloud.com/join/q0zkRjp3zk)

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