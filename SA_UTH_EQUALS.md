# Definition

SA_UTH_EQUALS is the **default macro** used for unit tests to test equality:
```cpp
SA_UTH_EQUALS(__lhs, _rhs, ...)
```

# How to use
## Simple use
```cpp
int i = 4;

SA_UTH_EQUALS(i, i)
```
Output in **default** _verbosity_:
```
[UTH] Test: Sa::UTH::Equals(i, i) -- l:<line>:
Success
```

## Variadic Parameters

SA_UTH_EQUALS can also be used with **params** and will output each param with their **names** and **values** in **default** _verbosity_ before the test result. The additional params are:
- **uint32** _size_ used when _lhs and _rhs are pointers.
- **T** _epsilon_ used as a threshold for equality.
```cpp
float i = 4.6f
float j = 1.25f
SA_UTH_EQUALS(j, j));
SA_UTH_EQUALS(j, j, FLT_EPSILON));

float ftab1[] = { 1.45f, 8.36f, 1.247f };
float ftab2[] = { 1.45f, 8.36f, 945.9f };
SA_UTH_EQUALS(ftab1, ftab2, 3));
SA_UTH_EQUALS(ftab1, ftab2, 3, FLT_EPSILON));
```
Output in **default** verbosity:
```
[UTH] Test: Sa::UTH::Equals(i, j) -- l:<line>:

i:
4.6

j:
1.25

Failure


[UTH] Test: Sa::UTH::Equals(i, j, FLT_EPSILON) -- l:<line>:

i:
4.6

j:
1.25

FLT_EPSILON:
0.000001

Failure


[UTH] Test: Sa::UTH::Equals(ftab1, ftab1, 3) -- l:<line>:

ftab1:
{ 1.45, 8.36, 1.247 }

ftab2:
{ 1.45, 8.36, 945.9f }

Failure


[UTH] Test: Sa::UTH::Equals(ftab1, ftab1, 2, FLT_EPSILON) -- l:<line>:
Success
```

# More Examples
Check [_main_success.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/main_success.cpp) or [_main_failure.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Failure/main_failure.cpp) for examples of use.