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

# Options
The user can specify [options](CMake-Options) during the project generation command (cmake -G).

# More Examples
Deploy and test **commands** can be found in [_DeployAndTest.sh_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/DeployAndTest.sh) and [_DeployAndTest.bat_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/DeployAndTest.bat).