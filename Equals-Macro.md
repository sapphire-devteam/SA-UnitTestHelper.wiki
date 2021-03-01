# SA_UTH_EQ

SA_UTH_EQ is the **default macro** used for unit tests to test equality.

## Signature
```cpp
SA_UTH_EQ(__lhs, _rhs, _args...)
```

## Simple use
```cpp
int i = 4;

SA_UTH_EQ(i, i);
```
Output in **default** _verbosity_:
```
[SA-UTH] Success: Sa::UTH::Equals(i, i) -- l:<line>
```

## Variadic Parameters

SA_UTH_EQ can also be used with **params** and will output each param with their **names** and **values** in **default** _verbosity_ before the test result. The additional params are:
- **uint32** _size_ used when _lhs and _rhs are pointers.
- **T** _epsilon_ used as a threshold for equality.
```cpp
float i = 4.6f;
float j = 1.25f;
SA_UTH_EQ(j, j);
SA_UTH_EQ(j, j, FLT_EPSILON);

float ftab1[] = { 1.45f, 8.36f, 1.247f };
float ftab2[] = { 1.45f, 8.36f, 945.9f };
SA_UTH_EQ(ftab1, ftab2, 3);
SA_UTH_EQ(ftab1, ftab2, 2, FLT_EPSILON);
```
Output in **default** verbosity:
```
[SA-UTH] Failure: Sa::UTH::Equals(i, j) -- l:<line>
i:
4.6
j:
1.25
[SA-UTH] Failure: Sa::UTH::Equals(i, j, FLT_EPSILON) -- l:<line>
i:
4.6
j:
1.25
FLT_EPSILON:
0.000001
[SA-UTH] Failure: Sa::UTH::Equals(ftab1, ftab2, 3) -- l:<line>
ftab1:
{ 1.45, 8.36, 1.247 }
ftab2:
{ 1.45, 8.36, 945.9f }
[SA-UTH] Success: Sa::UTH::Equals(ftab1, ftab2, 2, FLT_EPSILON) -- l:<line>
```

# More Examples
See [main_macro_equals.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/MacroEquals/main_macro_equals.cpp), [main_success.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/main_success.cpp) or [main_failure.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Failure/main_failure.cpp) for examples of use.