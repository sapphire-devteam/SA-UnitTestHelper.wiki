# Definition

UTH_MFUNC_TEST is the **macro** used to test a _member function_:
```cpp
UTH_SFUNC_TEST(_caller, _func, args...)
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
UTH_SFUNC_TEST(c1, MyFunc)
```
Output in **default** _verbosity_:
```
[UTH] Test: c1.MyFunc() -- l:<line>:
Success
```

## Variadic Parameters

UTH_MFUNC_TEST can also be used with **params** and will output each param with their names and values before the test result:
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

UTH_SFUNC_TEST(c1, MyFunc, i, j)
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