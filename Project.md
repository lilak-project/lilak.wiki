Project directories are the separate part of lilak repository. Users may create directory or clone project into top directory of lilak. 

# Structure of project

Source files of the project must be contained one of following sub-directories:
- container
- detector
- task
- tool
- geant4

Put source and header files to corresponding directory, and they will be added to lilak library when one runs `configure.sh`.

`configure.sh` macro ...