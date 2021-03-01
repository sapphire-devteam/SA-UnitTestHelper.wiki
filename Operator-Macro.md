SA_UTH_OP is the **macro** used to test an _operator_:

SA_UTH_OP will output each param **name** and **values** in **default** _verbosity_.

```cpp
struct TestClass
{
    std::string name;

    std::string ToString() { return name; }
    bool operator==(const TestClass& _rhs) { return name == _rhs.name; }
};

TestClass t1{ "TestClass 1" };
TestClass t2{ "TestClass 2" };

SA_UTH_OP(t1, ==, t2);
SA_UTH_OP(t1, ==, t1);
```
Output in **default** _verbosity_:
```
[UTH] Test: t1 == t2 -- l:<line>:

t1
TestClass 1

t2
TestClass 2

Failure

[UTH] Test: t1 == t1 -- l:<line>:
Success
```

# More Examples
Check [_main_success.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/main_success.cpp) or [_main_failure.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Failure/main_failure.cpp) for examples of use.