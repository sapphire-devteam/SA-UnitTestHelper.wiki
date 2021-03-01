# SA_UTH_OP
SA_UTH_OP is the **macro** used to test an _operator_:

## Signature

```cpp
SA_UTH_OP(_lhs, _op, _rhs)
```

## Simple use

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
[SA-UTH] Failure: t1 == t2 -- l:<line>
t1:
TestClass 1
t2:
TestClass 2
[SA-UTH] Success: t1 == t1 -- l:<line>
```

# SA_UTH_ROP
SA_UTH_ROP is the variant **macro** used to test an operator with a **return value**.

## Signature

```cpp
SA_UTH_ROP(_res, _lhs, _op, _rhs)
```

## Simple Use

```cpp
struct TestClass
{
    // Code.
    int operator+(const TestClass& _rhs) { return 10; }
};

const int successRes = 10;
const int failureRes = 2;
SA_UTH_OP(successRes, t1, +, t2);
SA_UTH_OP(failureRes, t1, +, t2);
```
Output in **default** _verbosity_:
```
[SA-UTH] Success: t1 + t2 == successRes -- l:<line>
[SA-UTH] Failure: t1 + t1 == failureRes -- l:<line>
t1:
TestClass 1
t2:
TestClass 2
t1 + t1:
10
failureRes:
2
```

# More Examples
See [main_macro_op.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/MacroOp/main_macro_op.cpp), [main_success.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/main_success.cpp) or [main_failure.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Failure/main_failure.cpp) for examples of use.