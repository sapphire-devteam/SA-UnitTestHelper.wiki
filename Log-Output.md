UTH provides a complete **console** and **file** log output, which is _enabled_ by **default**.

# Console

## Dynamic toggle

UTH::bCslLog is the **toggle** for console output. it can be set _dynamically_ at any time:
```cpp
// output in console.
SA_UTH_SFUNC(MyFunc())

// Disable console output.
UTH::bCslLog = false;

// Not output in console.
SA_UTH_SFUNC(MyFunc())
```

## Static toggle

To disable the **console** log output _statically_, you can use the `SA_UTH_DEFAULT_CSL_LOG` preprocessor by either using the [CMake options](CMake-Options) or by defining yourself `SA_UTH_DEFAULT_CSL_LOG` value before including the header-file.\
The _static toggle_ only sets the **default value** of UTH::bCslLog, which can still be set _dynamically_.
```cpp
#define SA_UTH_DEFAULT_CSL_LOG 0
#include "SA-UnitTestHelper.hpp"

// code
```

# File

## Dynamic toggle

UTH::bFileLog is the **toggle** for file output. it can be set _dynamically_ at any time:
```cpp
// output in file.
SA_UTH_SFUNC(MyFunc())

// Disable file output.
UTH::bFileLog = false;

// Not output in file.
SA_UTH_SFUNC(MyFunc())
```

## Static toggle

To disable the **file** log output _statically_, you can use the `SA_UTH_DEFAULT_FILE_LOG` preprocessor by either using the [CMake options](CMake-Options) or by defining yourself `SA_UTH_DEFAULT_FILE_LOG` value before including the header-file.\
The _static toggle_ only sets the **default value** of UTH::bFileLog, which can still be set _dynamically_.
```cpp
#define SA_UTH_DEFAULT_FILE_LOG 0
#include "SA-UnitTestHelper.hpp"

// code
```

# More Examples
Check [main_callbacks.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Callbacks/main_callbacks.cpp) for example of UTH::bCslLog.