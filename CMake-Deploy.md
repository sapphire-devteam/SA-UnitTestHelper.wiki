Once your _ctests_ are ready, you need to **deploy** your project **before** running the tests.\
Here are simple deploy commands using _Ninja Generator_ (see [CMake documentation](https://cmake.org/cmake/help/latest/guide/tutorial/index.html#build-and-test) for more details).

```
# Create generator folder.
mkdir -p Build/Ninja/Debug

# Generate project.
cmake -B Build/Ninja/Debug -DCMAKE_BUILD_TYPE=Debug -G Ninja

# Build project.
cmake --build Build/Ninja/Debug --config Debug --verbose
```

## GUI
Another easy way to deal with deployment is by using [CMake-GUI](https://cmake.org/cmake/help/latest/manual/cmake-gui.1.html?highlight=gui) using the command ```cmake-gui.exe .``` in the root folder.

![cmake-gui_generate](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/gh-pages/wiki/cmake-gui_generate.png)

Click **Generate** after specifying your **source code** and **binaries built** folders and then the [options](CMake-Options) to be edited will be shown.

![[cmake-gui_options]](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/gh-pages/wiki/cmake-gui_options.png)

The change of any options needs to be followed by **Configure** and **Generate** again.\
Then use the **Open Project** button to build your project by using the **selected IDE**.

# More Examples
Deploy and test **commands** can be found in [_DeployAndTest.sh_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/DeployAndTest.sh) and [_DeployAndTest.bat_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/DeployAndTest.bat).