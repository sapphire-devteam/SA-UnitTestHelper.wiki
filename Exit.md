# UTH::Exit
UTH::Exit is the resulted **int** from all run unit tests.
This variable should be used as the **return value** of your **main** in order to be combined with your _CI_ (continuous integration) tools (ex: cmake) as follow:

```cpp
int main()
{
    // run tests.

    return UTH::exit;
}
```

UTH::Exit is set to 1 when **at least one test** has failed.
If you run multiple tests at the same time and one of them fails, by _default_, other tests will still be run. To avoid this behavior you can use the 
`UTH_EXIT_ON_FAILURE` preprocessor before including the helper:
```cpp
#define UTH_EXIT_ON_FAILURE 1
#include "SA-UnitTestHelper.hpp"

// code
```

# UTH::localExit
UTH::localExit is the resulted **int** from a series of run unit tests.
Local exit is paired with the use of [UTH_RUN_TEST](UTH_RUN_TEST)
```cpp
void SomeTests()
{
    // Run unit tests.
}

UTH_RUN_TEST(SomeTests());
// UTH::localExit.
```