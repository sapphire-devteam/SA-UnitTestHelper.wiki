# SA_UTH_MF
SA_UTH_MF is the **macro** used to test a _member function_:

## Signature
```cpp
SA_UTH_MF(_caller, _func, args...)
```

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
SA_UTH_MF(c1, MyFunc);
```
Output in **default** _verbosity_:
```
[SA-UTH] Success: c1.MyFunc() -- l:<line>
```

## Variadic Parameters

SA_UTH_MF can also be used with **params** and will output each param with their names and values before the test result:
```cpp
class MyClass
{
public:
    std::string name;

    bool MyFunc(int _i, float _j) { return false; } // Error.

    std::string ToString() const { return name; }
};

MyClass c1 { "Test class 1" };
int i = 4;
float j = 5.2f;

SA_UTH_MF(c1, MyFunc, i, j);
```
Output in **default** _verbosity_:
```
[SA-UTH] Failure: c1.MyFunc(i, j) -- l:<line>
c1:
Test class 1
i:
4
j:
5.200000
```

# SA_UTH_RMF
SA_UTH_RMF is the variant **macro** used to test a _member function_ with a **return value**.

## Signature
```cpp
SA_UTH_RFM(_res, _caller, _func, args...)
```

## Simple Use
```cpp
class MyClass
{
public:
    std::string name;

    int MyAdd(int _i, int _j) { return _i + _j; }

    std::string ToString() const { return name; }
};

MyClass c1 { "Test class 1" };
int i = 4;
int j = 6;
const int successRes = 10;
const int failureRes = 4;

SA_UTH_RMF(successRes, c1, MyFunc, i, j);
SA_UTH_RMF(failureRes, c1, MyFunc, i, j);
```
Output in **default** _verbosity_:
```
[SA-UTH] Success: c1.MyFunc(i, j) == successRes -- l:<line>
[SA-UTH] Failure: c1.MyFunc(i, j) == failureRes -- l:<line>
c1:
Test class 1
i:
4
j:
6
c1.MyFunc():
10
failureRes:
4
```

# More Examples
See [main_macro_mfunc.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/MacroMFunc/main_macro_mfunc.cpp), [main_success.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/main_success.cpp) or [main_failure.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Failure/main_failure.cpp) for examples of use.