# Intro
We have planned the creation of a mechanism that will allow remote updating of the map library.

This mechanism is based on the [application versioning](https://github.com/fallout-community/fww-force-builder/wiki/Versioning-functions#application-version), [set versioning](https://github.com/fallout-community/fww-force-builder/wiki/Versioning-functions#set-version), and [roster versioning](https://github.com/fallout-community/fww-force-builder/wiki/Versioning-functions#roster-version) functions.

# How it works
We host the remote map library in a separate git repository.

This library contains all the latest versions of sets. However, with git's versioning mechanisms, it is possible to obtain previous versions by short hash. It also requires support for the set deprecation flag.

The library consists of folders and .json (.yaml?) files.

# Structure of repository
# Workflow
> Not starts on loading
