Welcome to the UnitTestHelper wiki!

UnitTestHelper is a **single header file** that provides you simple macro for easier **unit testing**.

# Quick use demo

```cpp
class MyClass
{
public:
    int value;

    // Member method.
    bool MemMethod(int _i, float _j) { return false; } // Error.

    // Static method.
    static bool StaticMethod(int _i, float _j) { return true; }

    // Operator.
    bool operator==(const MyClass& _other) const { return true; }

    std::string ToString() const { return to_string(value); }
};

// Static method outside of class.
bool TestMethod(int _i, float _j)
{
    return false; // Error
}


// main.cpp
int main()
{
    MyClass c1 { 27 };
    int i = 4;
    float j = 12.11f;

    UTH_EQUALS_TEST(i, i);

    UTH_SFUNC_TEST(TestMethod, i, j)

    UTH_MFUNC_TEST(c1, MemMethod, i, j)
    UTH_SFUNC_TEST(MyClass::StaticMethod, i, j)
    UTH_OP_TEST(c1, ==, c1)

    return UTH::exit;
}
```
Output in **default** _verbosity_ level:
```
[UTH] Test: Sa::UTH::Equals(i, i) -- l:<line>:
Success


[UTH] Test: TestMethod(i, j) -- l:<line>:

i:
4

j:
12.11000

Failure


[UTH] Test: c1.MemMethod(i, j) -- l:<line>:

c1:
27

i:
4

j:
12.11000

Failure


[UTH] Test: MyClass::StaticMethod(i, j) -- l:<line>:
Success


[UTH] Test: c1 == c2 -- l:<line>:
Success
```