# SA_UTH_INIT
UTH provides a light **set of tools**, which needs to be initialized at the beginning of the program by using the macro `SA_UTH_INIT`.
```cpp
int main()
{
    SA_UTH_INIT();

    // run tests.
}
```

# SA_UTH_EXIT
UTH::exit is the resulted **int** from all run unit tests: its value is set to 1 if **at least one test** has failed.\
In order to be combined with your _CI_ (continuous integration) tools (ex: CMake), the macro `SA_UTH_EXIT()` should be called at the end of the **main** to generate the exiting code.
```cpp
int main()
{
    SA_UTH_INIT();

    // run tests.

    SA_UTH_EXIT();
}
```

# Exit on failure
If you run multiple tests at the same time and one of them fails, by _default_, other tests will still be run.\
To avoid this behavior you can use the 
`SA_UTH_EXIT_ON_FAILURE` preprocessor, either by using the [_CMake options_](CMake-Options) or by defining yourself `SA_UTH_EXIT_ON_FAILURE` before including the header-file:
```cpp
#define SA_UTH_EXIT_ON_FAILURE 1
#include "SA-UnitTestHelper.hpp"

// code
```