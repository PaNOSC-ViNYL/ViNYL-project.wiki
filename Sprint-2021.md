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
