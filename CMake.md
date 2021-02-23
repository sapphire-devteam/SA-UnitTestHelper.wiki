In order to run unit-tests using CMake, you need to set up your [**ctests**](https://cmake.org/cmake/help/latest/guide/tutorial/index.html#testing-support) inside your _CMakeList.txt_ file:

## CMakeList commands

First, add a new buildable executable that will run all of your tests using [add_executable](https://cmake.org/cmake/help/latest/command/add_executable.html)
```
add_executable(Vec2_UnitTest Source/Tests/Vec2_UnitTests.cpp)
```

Then, if it's not already called, you have to enable the tests for your project by calling [enable_testing](https://cmake.org/cmake/help/latest/command/enable_testing.html)
```
enable_testing()
```

Now is the time to define the _ctest_ that will run this executable using the [add_test](https://cmake.org/cmake/help/latest/command/add_test.html) command.
```
add_test(NAME CVec2_UnitTest COMMAND Vec2_UnitTest --config $<CONFIGURATION> --exe $<TARGET_FILE:Vec2_UnitTest>)
```

Find the **whole CMakeLists.txt** in the root folder of the repository.


## Deploy

Once your _ctests_ are ready, you need to **deploy** your project **before** running the tests.
Here are simple deploy commands using _Ninja Generator_ (see [CMake documentation](https://cmake.org/cmake/help/latest/guide/tutorial/index.html#build-and-test) for more details).

```
# Create generator folder.
mkdir -p Build/Ninja/Debug

# Generate project.
cmake -B Build/Ninja/Debug -DCMAKE_BUILD_TYPE=Debug -G Ninja

# Build project.
cmake --build Build/Ninja/Debug --config Debug --verbose
```

## Testing

After deploying is finally the time to **run** our _ctests_:

```
# ctest must be triggered in the built folder.
cd Build/Ninja/Debug

# Execute ctests.
ctest -C Debug -V
```

Deploy and test **commands** can be found in _Examples/DeployAndTest.sh_ and __Examples/DeployAndTest.bat_.