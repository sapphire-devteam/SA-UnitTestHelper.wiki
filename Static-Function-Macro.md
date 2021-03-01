# SA_UTH_SF 

SA_UTH_SF is the **macro** used to test a static _function_.

## Signature
```cpp
SA_UTH_SF(_func, _args...)
```

## Simple use
```cpp
bool TestFunc() { return true; }

SA_UTH_SF(TestFunc);
```
Output in **default** _verbosity_:
```
[SA-UTH] Success: TestFunc() -- l<line>
```

## Variadic Parameters

SA_UTH_SF can also be used with **params** and will output each param with their **names** and **values** in **default** _verbosity_ before the test result:
```cpp
bool TestFunc(int _i, float _j) { return false; } // Error.

int i = 9;
float j = 1.25f;
SA_UTH_SF(TestFunc, i, j);
```
Output in **default** _verbosity_:
```
[SA-UTH] Failure: TestFunc(i, j) -- l:<line>
i:
9
j:
1.250000
```

# SA_UTH_RSF
SA_UTH_RSF is the variant **macro** used to test a static _function_ with a **return value**

## Signature
```cpp
SA_UTH_RSF(_res, _func, _args...)
```

## Simple use
```cpp
int AddFunc(int _i, int _j) { return i + j; }

int i = 9;
int j = 1;
const int successRes = 10;
const int failureRes = 4;

SA_UTH_RSF(successRes , AddFunc, i, j);
SA_UTH_RSF(failureRes, AddFunc, i, j);
```
Output in **default** _verbosity_:
```
[SA-UTH] Success: AddFunc(i, j) == successRes -- l:<line>
[SA-UTH] Failure: AddFunc(i, j) == failureRes -- l:<line>
i:
9
j:
1
AddFunc():
10
failureRes:
4
```

# More Examples
See [main_macro_sfunc.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/MacroSFunc/main_macro_sfunc.cpp), [main_success.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/main_success.cpp) or [main_failure.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Failure/main_failure.cpp) for examples of use.