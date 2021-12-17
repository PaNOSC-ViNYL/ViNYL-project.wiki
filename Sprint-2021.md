# 2021-12-17
## Carsten
### Good
* worked as a team
* C. managed to contribute to the reviews
* enjoyed collegial, productive, supportive atmosphere
* lpv now much closer to being ready for release
* could rely on others to organize tasks
### Not good
* Tasks not completely done
* did not make use of the scrum board
* lost track of what is still to be done
* did not update time estimates or remove tasks that will not get done
* did not involve Juan and *Gergo* to the best of their abilities
* could not contribute any code but that's in the nature of things

### Improve
* use the board (share it in the meetings and force people to relate to the board)
* be more realistic about what can be done in 14 days
* don't plan to contribute code myself but focus on review and oversight

### Feedback
* Jun:
    * appreciates review efforts
    * Carsten should even more focus on review and training

## Juncheng
### Good:
* power as a team
* comments and guidance on data class
* value of discussion
* learned a lot from others' inputs
### Not good:
* efficient communication
### Suggestions
* Meet weekly

## Mads:
### Good
* close collaboration
* took the time to meet and discuss before jumping into coding
* Enjoyed meetings
* consistent notes
### Not good
* add review column to board
* prioritize review tasks
* big tasks, hard to break down, e.g. rewrite mcstasscript for libpyvinyl

### Improve
* Involve Gergo and Juan in coding tasks

## Shervin
### Good
* Enjoyed sprint
* successfull because tasks related to the same library, connected
* could schedule discussions
* Time estimates not correct but realized other things missing were added and done
* Having big tasks was good because overall understanding crucial for success, otherwise would have jumped back and 
forth much more
* used slack efficiently
* overall positively impressed and happy about the outcome

### Not good
* review not prompt enough
* time estimates not correct

### Improve
* Take time to discuss "over coffee" (applies to in-person sprints)
* Try to meet in person (seconded by Jun)
* Carsten's role should not be to manage people but individuals should step up to open tasks
* Weekly meeting ok but should be topical on certain tasks

## Gergo
### Good
* enjoyed the sprint, got to know what others are doing
### Not good
* task not involved with others
### Improve
* would be happy to contribute to central developments

## Aljosa
### Good
* initiated new activities on oasys and involve esrf people
* link tasks from WP8 and deployment of oasys in e-learning platform
* learned a lot

### Not good
* did not finish 2nd container
* not comfortable with IT heavy tasks

### Improve
* nothing special, events improved by themselves
* coordinate with oasys developers before sprint




## Retrospective
# 2021-12-15
## Demo session
* recording stored locally by Carsten (Zoom/2021-12-15 15.07.46 PaNOSC WP5 meeting)
### Manuel: libpyvinyl in shadow
    * use lpv to define and launch shadow calculation
    * add shadow-lpv py script in oasys
    -> lpv can be used in simple way to use native containers and interface calculations
    * many lpv features not used here
    * Aljosa comments:
        * oasys container can now be launched in jupyter hub, could with this create shadow script nad execute in docker container
        * 
### Aljosa: openpmd raytracing definition and PR to main repo and oasys docker containers
    * PR submitted, awaiting review
    * docker container:
        * local container ready for use, container with xpra (for remote execution) included is still WIP
        * docker run oasys-local... dl's and starts oasys in user space
    
    * Andy comments:
        * recently getting x11 in containers up and running was difficult. Marco replies that with xpra this is much easier. xpra can be insntalled in the docker image. it opens its own env including oasys and sends it to user backend through browser
        
### Juncheng: Libpyvinyl overview and data class
#### Data class
    * each calculator requires different input and output
    * implemented BaseData class to abstract the data objects for various calculators
    * communication with files is handled here
    * BaseFormat complements data class to handle formatted file on disk IO 
    * Parameters class is the state engine for the simulation engines (calculators)
    * usage example: PlusMinus. Two calculators with different IO mechanisms (file, object)

### Mads: lpv in mcstasscript
    * project overview: lpv integration in simex, mcstasscript, shadow/oasys
    * libpyvinyl is now used in McStasScript (in sep. branch)
    * mcstasscript now issues as depr. warning if parameters are set the old way
    * this will become the standard way to run mcstasscript in the long run, will have to wait for pip release of lpv.

### Shervin: various updates on lpv
    * support for numpy array as parameters in lpv
    * support for phys. quantities and units in lpv
    * naming of accessors for value not final yet
   
    
    
    
    
    
# 2021-12-14
## Morning sprint
### Carsten 
* review for shervin, will review Mads' work (mcstasscript)
### Shervin
* plans to finish until tomorrow
### Manuel
* vacation yesterday
* will look into lpv interface in shadow
### Aljosa
* windows subsystem: should work, needs a bit more testing and tweaking
### Gergo
* problems with mcstas version 3 not working
* ancient python versions ?
* Mads will look into this issue

### Mads
* all unittests are now green
* will add more unittests and update docs, to make ready to merge into master

### Juncheng
* discussion base data and base format
* will prepare PR today
* created example project "plusminus" to demonstrate usage of lpv data and format classes -> should become integration test
* needs to remove `save_h5()` method from BaseCalculator
* 2 PRs: change in BaseCalculator, Integration test + examples

### Juan
#### Presentation: Heat load transport with oasys
* Finite Elements analysis of power load in new insertion devices (short period, cpmu16)
* photons/s absorbed in frontend elements needed to estimate pump speed and capacity
* front end: connection between storage ring and beamline
* very nice presentation, maybe can become teaching material for wp8

# 2021-12-13
## Morning sprint
### Carsten
* suggests to make a drawing for data class and relations to other entities
* offers to do more review
### Mads
* almost finished usage of lpv in mcstasscript
* can put a few things to review today
* suggests to have a retrospective on friday (agreed)
### Shervin
* changed type management in units and data
* will fix dumping issue today
### Gergo
* back in office
* will run mcstas calculation today and prepare results for presentation
### Aljosa
* met manuel on docker containers
* needs to find way how to use container on windows
### Juan
* continued on heat load scripts
* presentation tomorrow at 9
### Juncheng
* cleaned up data class, now refactoring into discussed structure

### AoB
* Demo on Dec. 15 at 15:00 on zoom

# 2021-12-10
## Morning sprint
### Carsten
* continue reviews as possible
### Aljsoa
* docker issues solved
* now testing on different hardware
* can pull from dockerhub and run locally
* no performance checks so far but no drastic effects expected. will look into this as well -> add to gh issue
* Manuel is interested in testing 
### Shervin
* pint integration, unittests gave errors, most solved, will continue that
### Gergo
* met juncheng, had to work on other issues

### Mads
* Tested lpv.parameters, seeked opinions on interface design, PR implementing is ready for review
* default values: calculator looses information on default values, so next usage will start from non-defaults
* data class: will look further into it but so far unsure about proper usage
* pickling dynamic classes -> looking into workarounds.

### Juncheng
* updated data class: 
    * pseudocode examples
    * implementation of data class and format class, still in early stage, seeks feedback

# 2021-12-09
## Morning sprint
### Carsten
* review work
* available for discussion and review, wants to get back to wavefront props
### Shervin
* looks into pint, astropy too heavy
* pint needs en/decoder for serialization (transforms quantity into string)
* mixture of random object plus quantity not supported, problems with `is_legal()`
* suggests to add notes to dev. documentation
* json_tricks makes it easy to add en/decoders
* type hints -> used in some places. -> add task (Mads)
* pytest vs. unittests, will look more into

### Mads
* mcstasscript works with basecalculator object
* not entirely happy about prepare_run method
* implemented iterators into parameters class, added examples
* board is not up to date
* hoping to get to instrument database

### Juncheng
* Data class
* Will push to branch (PR)

### Juan
* Working on scripts, advancing ok, demo on Tuesday

### Manuel
* nothing to add

### Aljosa
* was on vacation
* solved issues with "local" docker
* will touch "remote" docker

### Gergo
* received input from Mads
* would like to discuss with Juncheng to figure out data 
* will prepare draft on simex


# 2021-12-08
## Shervin
* finalized numpy support for parameters, review needed -> carsten, juncheng
* will look at pint module and implement units in lpv
## Mads
* played with lpv.parameters and calculator in mcstasscript
* discussion on data class
## Juncheng
* meeting with shervin and mads
* needs feedback from carsten
* howto return data from calculator -> carsten's feedback needed
* will create more examples
* continue discussion with shervin and mads

## Gergo
* fixed computer setup issues
* would like to meet with juncheng to clarify questions on simex data
* clarification about which simex branch to use?
* diffraction paper: various things to discuss with Mads first including which instrument to use

## Carsten
* review

## Manuel, Juan
* continue discussion on lpv, Juan working on heat load project


# 2021-12-07
## Juncheng
* Worked on dataclass including discussion with Carsten
* Meeting on data class today, 10:30
* Will continue work on the data class

## Shervin
* Read comments on Numpy pull request and updated accordingly
* Studied how the pint package works for units (nice, but a bigger change)
* Question for group: Parameters are physical properties (integers, floats, ...), but it does work for objects
    * Mads: Unit could be optional, if a pint object is given as unit, do unit checks otherwise not
    * Gregely: Should be consistent, don't have a string sometimes and pint object some times
    * Shervin: Would prefer some flexibility over consistency, but hears that consistency is important
    * Manuel: Useful to have option of putting other kinds of objects into parameter objects! Requirements, (== , <= required)

## Mads
* Reviewed Shervins Numpy branch
* Looked at Junchengs Data class
* Figuring out how the Calculator class is best used in McStasScript

## Gergo
* Could not access ELI from home, WFH setup now ready

## Manuel
* Working in the scripting application
* New project in shadow3 with libpyvinyl bindings, practically working

## Juan
* Working with Manuel on the scripts
* Reviewing material for Oasys school

## Aljosa
* Trouble with Docker container, probably permissions, will most likely be finished today


# 2021-12-06 (Santa Claus)
## Juncheng
* needs help with designing the data class
     * will continue discussion in gh issues https://github.com/PaNOSC-ViNYL/libpyvinyl/issues/26
     * meet tomorrow morning with all involved
## Shervin
* will follow PRs and provide comments
* code formatting issues, incompatibilities between packages 
* can documentation for develop branch be built locally or checked on readthedocs
* needs feedback from Mads.
* will look into raytracing api again

## Mads
* will look through PRs and look into using Calculator class in mcstasscript
* PR got merged maybe prematurely, this happened due to replacing old develop branch

## Gergo

## Manuel
* not much to add, will contribute to lpv discussion
* will adjust shadow calculator as soon as it matures
* shervin suggests starting that already to see requirements

## Juan
* cont. on heat load work
* take a look at oasys docs

## Aljosa
* almost finished local docker container
* will put new repo recipe and image into new repo and make ready for testing by Manuel
* will proceed with xpra container and take part in technical meeting on wednesday

# 2021-12-03
## Morning scrum
### Manuel
* will review data class and be in the meeting at 2:30 ()
### Juan
* cont. working on heat transport
### Mads
* pyvinyl deps into mcstasscript. parameter class now based on lpv. works
* container class for organizing parameters works but needs access to hidden attributes, so needs more accessor methods
* unittests work
* ordered dict (done by shervin) has a PR.
* value is a property now.
* will continue experimenting with main objects
* manuel asks for naming conventions to streamline naming, deferred to future for now
* will think about IO in data class

### Shervin
* looked into Mads' PR and rebased his branch on that
* submitted PR 28, reviewers are Mads, Jun, Carsten
* uses black to control code formatting -> can use git hook
* looked at data class
* followed submission of raytracing submission to openpmd
* started refactoring parameter classes to comply 
* will stop working on libpyvinyl and wait for changes and data class
* needs review of cpp raytracing openpmd api -> carsten will do it early next week

### Juncheng
* worked on data base class
* in data-api branch
* example ready
* needs to be reviewed, suggests meeting at 2:30pm to further discussion with manuel, shervin, carsten
* vinyl package should include all sim software and libpyvinyl

### Carsten
* put rtd link to readme and proj. description
* clean up dev branches
* issue with CI: 3.10 is interpreted as 3.1
* review data class, be in meeting
* suggest to use pint for units
# 2021-12-02
## Morning scrum
### Mads
* implemented libpyvinyl parameters in mcstasscript
* would like to replace dict by OrderedDict
* will add issue and prepare a PR with that change plus @property decorators in base classes
* stella will be back at work

### Shervin
* started implementing numpy arrays in lpv
* few changes:
    * checking on legal values now diffs between iterables and singletons
    * if each element has its own validity range, makes things complicated
    * all elements must be legal
    * logic of `is_legal()` method: 
    * tested with Mads' tests.
    * method should not depend on global parameter, have to think this through again.
    * json dumping works, needs extra py package
### Aljosa
* Had discussion with Stella, Manuel, Juan on docker containers
* Will make two containers:
    * one for local
    * one for xpra (x11 via web), this was further discussed in technical coordination meeting
* discussed PR of openpmd raytracing extension into mainline repo
    * last version: https://github.com/PaNOSC-ViNYL/openPMD-standard/blob/latest/EXT_BeamPhysics_PRAYTRACE.md
    * main change: want to align to BeamPhysics extension. 
    * cpp API exists
    * py binding is WIP (shervin, not part of this sprint, will communicate to Aljosa)
* will continue with local docker image
### Juncheng
* worked on Data class for lpv, prototype is in sep. branch https://github.com/PaNOSC-ViNYL/libpyvinyl/blob/dataAPI/libpyvinyl/BaseData.py
* will cont. today
### Manuel
* had meeting with several people (lpv, containers)
* works with Juan on xoppy libpyvinyl, needed to run scripts outside of oasys, needs a lot of testing
* would like to discuss with Juan
### Juan
* worked on xoppy lib for heat load transport
### Carsten
* Added gh issues pertaining to discussion with Manuel
* will revive lpv readthedocs today

# 2021-12-01
## Discussion on libpyvinyl 
* Manuel
* Shervin
* Mads
* Jun
* Carsten

### Parameters
* numpy array serialize/deserialize
* default parameter values support
* attribute accessors in parameters class
* add value to init:
### Collections:
* suggest to reorganize classes and modules
* expose all public classes in the __init__.py of libpyvinyl
### Calculator
* __data -> replace by Data object, is then responsible for openpmd serialization

### General:
* verbose function and variable names (set_parameters instead of setParams)
* snake_case vs. camelCase
* dump parameters into hdf5 file -> is part of work on openpmd
* move CI to github actions

# 9AM scrum meeting 
* Jun: starts on implementing libpyvinyl
* Aljosa: needs discussion with Manuel and Juan
* Manuel: needs input from libpyvinyl developers -> best would be to have this soon: today 2:30pm
* Mads: use libpyvinyl in McStasScript
* Stella: needs to travel back to sweden and will participate in the meeting on docker containers today
* Juan: Works on various oasys scripts
* Shervin: Raytracing openPMD (?)
