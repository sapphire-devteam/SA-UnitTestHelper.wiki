UTH_OP_TEST is the **macro** used to test an _operator_:

UTH_OP_TEST will output each param **name** and **values** in **default** _verbosity_.

```cpp
struct TestClass
{
    std::string name;

    std::string ToString() { return name; }
    bool operator==(const TestClass& _rhs) { return name == _rhs.name; }
};

TestClass t1{ "TestClass 1" };
TestClass t2{ "TestClass 2" };

UTH_OP_TEST(t1, ==, t2);
UTH_OP_TEST(t1, ==, t1);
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