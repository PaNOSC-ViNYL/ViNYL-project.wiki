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
