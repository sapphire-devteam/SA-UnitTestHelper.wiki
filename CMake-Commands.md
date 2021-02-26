In order to run unit-tests using CMake, you need to set up your [**ctests**](https://cmake.org/cmake/help/latest/guide/tutorial/index.html#testing-support) inside your _CMakeList.txt_ file:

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

# More Examples
You can find examples of CMake commands for SA-UnitTestHelper integration inside CMakeLists.txt files in the Examples/<example_name> folders:
- [Example project folder](https://github.com/sapphire-devteam/SA-UnitTestHelper/tree/main/Examples/Success)
- [Example CMakeList](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/CMakeLists.txt)