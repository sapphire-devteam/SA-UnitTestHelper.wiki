# Definition

SA_UTH_SFUNC is the **macro** used to test a static _function_:
```cpp
SA_UTH_SFUNC(_func, ...)
```

# How to use
## Simple use
```cpp
bool TestFunc() { return true; }

SA_UTH_SFUNC(TestFunc())
```
Output in **default** _verbosity_:
```
[UTH] Test: TestFunc()
Success
```

## Variadic Parameters

SA_UTH_SFUNC can also be used with **params** and will output each param with their **names** and **values** in **default** _verbosity_ before the test result:
```cpp
bool TestFunc(int _i, float _j) { return false; } // Error.

int i = 9;
float j = 1.25f
SA_UTH_SFUNC(TestFunc(i, j))
```
Output in **default** verbosity:
```
[UTH] Test: TestFunc(i, j) -- l:<line>:

i:
9

j:
1.250000

Failure
```