CMake provides an [option](https://cmake.org/cmake/help/latest/command/option.html) service to be set by the user.

# How to use

## Command Line
During the deployment, the user can specify options within the project generation command line by adding ```-D<option_name>=ON|OFF```:
```
cmake -G <generator_name> -DSA_UTH_EXAMPLES=ON -DSA_EXIT_ON_FAILURE=ON
```

## GUI
Options can be edited through the [CMake-GUI](https://cmake.org/cmake/help/latest/manual/cmake-gui.1.html) interface after generation:

## Visual Studio

# Options List
* SA_UTH_EXAMPLES:\
Adds UTH examples to the CMake tree (and allows the user to build them).
* [SA_EXIT_ON_FAILURE](https://github.com/sapphire-devteam/SA-UnitTestHelper/wiki/Exit#exit-on-failure):\
Exit code on first test failed.
* [SA_UTH_DEFAULT_CSL_LOG](https://github.com/sapphire-devteam/SA-UnitTestHelper/wiki/Console-Output#static-toggle):\
Enable/Disable console output by default (can be reset at runtime).