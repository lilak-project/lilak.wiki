```
lilak
│
├── CMakeLists.txt
├── configure.py
│
├── data
├── log
├── macros
├── source
│   ├── base
│   ├── container
│   │   ├── measurement
│   │   ├── readout
│   │   └── track
│   ├── geant4
│   ├── geometry
│   └── tool
│
├── Project-1
├── Project-2
├── ...
│
└── MyProject
    ├── CMakeLists.txt
    ├── container
    ├── detector
    ├── task
    ├── tool
    ├── geant4
    ├── source
    └── macros
```
---
### Top directory lilak
- CMakeList.txt for cmake.
- configure.sh script configures cmake options and sub-projects to add. run with `./configure.sh`.
- data directory is the default directory for writting root file
- log directory contains cmake scripts and some of the compiled information. It does not need to be touched in general.  
- macros directory contain rootlogon.C script for loading lilak lib, and dummy_class_writter. macros/dummy_class_writter directory contains macros for creating dummy lilak classes.
- source directory contains all the source and header files for lilak. Below are short descriptions for each sub-directories.
  - base : stearing classes
  - container : data container classes
  - geant4 : basic geant4 classes to work with lilak
  - geometry : geometry classes mostly created for track container classes.
  - tool : other tools such as fitter and pulse generator.

### Project
Project directories are the separate part of lilak repository. Users may create directory or clone project into top directory of lilak. The source files for the project must be contained in one of following sub-directories:
- container
- detector
- task
- tool
- geant4
Users do not have to create CMakeLists.txt since CMakeLists.txt files for each project are created from configure.sh.