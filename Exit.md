# UTH::exit
UTH::exit is the resulted **int** from all run unit tests.
This variable should be used as the **return value** of your **main** in order to be combined with your _CI_ (continuous integration) tools (ex: cmake) as follow:

```cpp
int main()
{
    // run tests.

    return UTH::exit;
}
```

UTH::exit is set to 1 when **at least one test** has failed.

## Exit on failure
If you run multiple tests at the same time and one of them fails, by _default_, other tests will still be run.\
To avoid this behavior you can use the 
`SA_UTH_EXIT_ON_FAILURE` preprocessor, either by using the [_CMake option_](CMake-Option) or by defining yourself `SA_UTH_EXIT_ON_FAILURE` before including the header-file:
```cpp
#define SA_UTH_EXIT_ON_FAILURE 1
#include "SA-UnitTestHelper.hpp"

// code
```