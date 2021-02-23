# Definition

UTH_SFUNC_TEST is the **macro** used to test a static _function_:
```cpp
UTH_SFUNC_TEST(_func, ...)
```

# How to use
## Simple use
```cpp
bool TestFunc() { return true; }

UTH_SFUNC_TEST(TestFunc())
```
Output in **default** _verbosity_:
```
[UTH] Test: TestFunc()
Success
```

## Variadic Parameters

UTH_SFUNC_TEST can also be used with **params** and will output each param with their **names** and **values** in **default** _verbosity_ before the test result:
```cpp
bool TestFunc(int _i, float _j) { return false; } // Error.

int i = 9;
float j = 1.25f
UTH_SFUNC_TEST(TestFunc(i, j))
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