CMake provides an [option](https://cmake.org/cmake/help/latest/command/option.html) service to be set by the user.

# Options List
* SA_UTH_EXAMPLES:\
Adds UTH examples to the CMake tree (and allows the user to build them).
* [SA_EXIT_ON_FAILURE](https://github.com/sapphire-devteam/SA-UnitTestHelper/wiki/Init-&-Exit#exit-on-failure):\
Exit code on first test failed.
* [SA_UTH_DEFAULT_CSL_LOG](https://github.com/sapphire-devteam/SA-UnitTestHelper/wiki/Log-Output#static-toggle):\
Enable/Disable console output by default (can be reset at runtime).
* [SA_UTH_DEFAULT_FILE_LOG](https://github.com/sapphire-devteam/SA-UnitTestHelper/wiki/Log-Output#static-toggle-1):\
Enable/Disable file output by default (can be reset at runtime).

# How to use

## Command Line
During the [deployment](CMake-Deploy), the user can specify options within the project generation command line by adding\
```-D<option_name>=ON|OFF```:
```
cmake -G <generator_name> -DSA_UTH_EXAMPLES=ON -DSA_UTH_DEFAULT_CSL_LOG=OFF
```

## GUI
Options can be edited through [deployment](CMake-Deploy) via the [CMake-GUI](https://cmake.org/cmake/help/latest/manual/cmake-gui.1.html) interface after generation:

![cmake_gui-options](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/gh-pages/wiki/cmake-gui_options.png)

The change of any options needs to be followed by **Configure** and **Generate** again.

## Visual Studio
You can set options during the development with Visual Studio by using the _CMakeSettings.json_. To generate one, right-click on your **root** _CMakeLists.txt_ and select "CMake settings for <project_name>":

![vs_gen_cmake_settings](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/gh-pages/wiki/vs_gen_cmake_settings.png)

Now click on your _CMakeSettings.json_ to edit the options:

![vs_cmake_options](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/gh-pages/wiki/vs_cmake_options.png)

After editing any options, you'll have to **reload** Visual Studio cache by clicking the link just above the option:

![vs_cmake_reload_cache](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/gh-pages/wiki/vs_cmake_reload_cache.png)