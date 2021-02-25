In order to run unit-tests using CMake, you need to set up your [**ctests**](https://cmake.org/cmake/help/latest/guide/tutorial/index.html#testing-support) inside your _CMakeList.txt_ file:

# CMake commands

First, you have to **enable the tests** for your project by calling [enable_testing](https://cmake.org/cmake/help/latest/command/enable_testing.html) if it has not been already called in your CMake tree.
```
enable_testing()
```

Then, add a new **buildable executable** that will run all of your tests using [add_executable](https://cmake.org/cmake/help/latest/command/add_executable.html)
```
add_executable(MyUnitTests MyUnitTests.cpp)
```

After this, you need to **link** the _SA-UnitTestHelper_, to be able to include SA-UnitTestHelper.hpp and use it, through the command [target_link_libraries](https://cmake.org/cmake/help/latest/command/target_link_libraries.html)
```
target_link_libraries(MyUnitTests <PRIVATE|PUBLIC> SA-UnitTestHelper)
```

Now is the time to define the _ctest_ that will run this executable using the [add_test](https://cmake.org/cmake/help/latest/command/add_test.html) command.
```
add_test(NAME CMyUnitTests COMMAND MyUnitTests --config $<CONFIGURATION> --exe $<TARGET_FILE:MyUnitTests>)
```

## Example
You can find examples of CMake commands for SA-UnitTestHelper integration inside CMakeLists.txt files in the Examples/<example_name> folders:
- [Example project folder](https://github.com/sapphire-devteam/SA-UnitTestHelper/tree/main/Examples/Success)
- [Example CMakeList](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/CMakeLists.txt)


# Deploy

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

# Testing

After deploying is finally the time to **run** our _ctests_:

```
# ctest must be triggered in the built folder.
cd Build/Ninja/Debug

# Execute ctests.
ctest -C Debug -V
```

Deploy and test **commands** can be found in _Examples/DeployAndTest.sh_ and _Examples/DeployAndTest.bat_.