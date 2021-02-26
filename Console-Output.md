UTH provides a complete **console** log output, which is _enabled_ by **default**.

# Static toggle
To disable the console log output **statically**, you can use the `SA_UTH_DEFAULT_CSL_LOG` preprocessor by either using the [_CMake option_](CMake-Option) or by defining yourself `SA_UTH_DEFAULT_CSL_LOG`  value before including the header-file.

### Example
```cpp
#define SA_UTH_DEFAULT_CSL_LOG 0
#include "SA-UnitTestHelper.hpp"

// code
```

# Dynamic toggle
The _static toggle_ only sets the default value of UTH::bCslLog, which can be set **dynamically**.

### Example
```cpp
// output in console.
SA_UTH_SFUNC(MyFunc())

// Disable console output.
UTH::bCslLog = false;

// Not output in console.
SA_UTH_SFUNC(MyFunc())
```
# More Examples
Check [_main_callbacks.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Callbacks/main_callbacks.cpp) for example of UTH::bCslLog.