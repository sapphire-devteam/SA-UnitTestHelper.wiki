# Definition

UTH_EQUALS_TEST is the **default macro** used for unit tests to test equality:
```cpp
UTH_EQUALS_TEST(__lhs, _rhs, ...)
```

# How to use
## Simple use
```cpp
int i = 4;

UTH_EQUALS_TEST(i, i)
```
Output in **default** _verbosity_:
```
[UTH] Test: Sa::UTH::Equals(i, i) -- l:<line>:
Success
```

## Variadic Parameters

UTH_EQUALS_TESTcan also be used with **params** and will output each param with their **names** and **values** in **default** _verbosity_ before the test result. The additional params are:
- **uint32** _size_ used when _lhs and _rhs are pointers.
- **T** _epsilon_ used as a threshold for equality.
```cpp
float i = 4.6f
float j = 1.25f
UTH_EQUALS_TEST(j, j));
UTH_EQUALS_TEST(j, j, FLT_EPSILON));

float ftab1[] = { 1.45f, 8.36f, 1.247f };
float ftab2[] = { 1.45f, 8.36f, 945.9f };
UTH_EQUALS_TEST(ftab1, ftab2, 3));
UTH_EQUALS_TEST(ftab1, ftab2, 3, FLT_EPSILON));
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
{ 1.45f, 8.36f, 945.9f }

Failure


[UTH] Test: Sa::UTH::Equals(ftab1, ftab1, 2, FLT_EPSILON) -- l:<line>:
Success
```