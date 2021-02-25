# Definition

UTH_RUN_TESTS is the macro used to run a **series of tests** grouped in a _function_. The variable UTH::localExit will be reset before starting the test and will store the result of the run series.

```cpp
void MyTests()
{
    // Some Tests.
    UTH_EQUALS_TEST(true, true);
    UTH_EQUALS_TEST(true, false);
}

int main()
{
    UTH_RUN_TESTS(MyTests())

    return UTH::exit;
}
```
Output in **default** _verbosity_:
```
=== Start: MyTests() ===
[UTH] Test: Sa::UTH::Equals(true, true) -- l<line>
Success


[UTH] Test: Sa::UTH::Equals(true, false) -- l<line>
Failure

=== End: MyTests() local exit: 1 ===
```