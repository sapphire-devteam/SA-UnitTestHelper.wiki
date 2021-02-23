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
[UTH] Test: Sa::UTH::Equals(i, i)
Success
```