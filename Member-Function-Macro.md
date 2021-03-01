# Definition

SA_UTH_MFUNC is the **macro** used to test a _member function_:
```cpp
SA_UTH_MFUNC(_caller, _func, args...)
```

# How to use
## Simple use
```cpp
class MyClass
{
public:
    std::string name;

    bool MyFunc() { return true; }

    std::string ToString() const { return name; }
};

MyClass c1 { "Test class 1" };
SA_UTH_MFUNC(c1, MyFunc)
```
Output in **default** _verbosity_:
```
[UTH] Test: c1.MyFunc() -- l:<line>:
Success
```

## Variadic Parameters

SA_UTH_MFUNC can also be used with **params** and will output each param with their names and values before the test result:
```cpp
class MyClass
{
public:
    std::string name;

    bool MyFunc(int _i, float _j) { return true; } \\ Error.

    std::string ToString() const { return name; }
};

MyClass c1 { "Test class 1" };
int i = 4;
float j = 5.2f;

SA_UTH_MFUNC(c1, MyFunc, i, j)
```
Output in **default** _verbosity_:
```
[UTH] Test: c1.MyFunc(i, j) -- l:<line>:

c1:
Test class 1

i:
4

j:
5.200000

Failure
```

# More Examples
Check [_main_success.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/main_success.cpp) or [_main_failure.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Failure/main_failure.cpp) for examples of use.