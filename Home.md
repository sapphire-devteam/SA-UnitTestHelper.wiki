Even if some people say _testing_ is _doubting_, it was a **wise decision** to come here. Welcome to the SA-UnitTestHelper wiki!

SA-UnitTestHelper (UTH) is part of the **Sapphire tools** and can be used as an outside module without **dependencies**.\
It is composed of a **single header file** that provides you a complete set of tools for easier **unit testing**.

# Quick use demo
```cpp
// Run test that compares lhs and rhs using == operator.
SA_UTH_EQUALS(lhs, rhs);

// Run a test that executes a static function.
SA_UTH_SFUNC(Vec2::Equals, v1, v2);

// Run a test that executes a member function.
SA_UTH_MFUNC(v1, IsEqual, v2);

// Run a test that executes an operator.
SA_UTH_OP(v1, ==, v2);

// Run a group of tests.
SA_UTH_GROUP(MyGroupOfTest())
```

# Why should I use it?
- Quick and easy [macros](Test-Macros).
- Automatic [console output](Console-Output).
- Flexible [Callbacks](Callbacks) for custom integration of tests processing.
- [CMake](CMake) integration for **cross-platform** unit testing.