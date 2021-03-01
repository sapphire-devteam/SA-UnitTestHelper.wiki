Even if some say _testing_ is _doubting_, it was a **wise decision** to come here. Welcome to the SA-UnitTestHelper wiki!

SA-UnitTestHelper (UTH) is part of the **Sapphire tools suite** and can be used as an outside module **without dependencies**.\
It is composed of a **single header file** that provides you a complete set of tools for easier **unit testing**.

# Quick use demo
```cpp
// Init tools for unit testing.
SA_UTH_INIT();

// Run test that compares lhs and rhs using == operator.
SA_UTH_EQ(lhs, rhs);

// Run a test that executes a static function.
SA_UTH_SF(Vec2::Equals, v1, v2);

// Run a test that executes a member function.
SA_UTH_MF(v1, IsEqual, v2);

// Run a test that executes an operator.
SA_UTH_OP(v1, ==, v2);

// Run a group of tests.
SA_UTH_GP(MyGroupOfTest());

// Exit code with all unit test results.
SA_UTH_EXIT();
```

# Why should I use it?
- Quick and easy [macros](Test-Macros).
- Set of useful tools: [ToString](ToString), [Random](Random)...
- Automatic [console output](Console-Output).
- Flexible [Callbacks](Callbacks) for custom integration of tests processing.
- [CMake](CMake) integration for **cross-platform** unit testing.

# More Examples
Check the [Examples/](https://github.com/sapphire-devteam/SA-UnitTestHelper/tree/main/Examples) folder for more detailed examples of use for each features.\
\
Check some repositories that use **SA-UnitTestHelper** module:
- [SA-Core](https://github.com/sapphire-devteam/SA-Core/tree/main/Tests/UnitTests)
- [SA-Maths](https://github.com/sapphire-devteam/SA-Maths/tree/main/Tests/UnitTests)