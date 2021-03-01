UTH allows the creation of **group of tests**: UTH::Group.
A group has its own exit code: _localExit_.

# SA_UTH_GP
The easiest way to run a **group of test** is to use **SA_UTH_GP**, which takes a function as parameters.
```cpp
void TestGroup1()
{
    // Some tests.
    SA_UTH_EQ(4, 4);
    SA_UTH_EQ(3, 3)
}

SA_UTH_GP(TestGroup1())
```
Output with **default** _verbosity_:
```
[SA-UTH] Group: TestGroup1()
    [SA-UTH] Success:  Sa::UTH::Equals(4, 4) -- l:<line>
    [SA-UTH] Success:  Sa::UTH::Equals(3, 3) -- l:<line>
[SA-UTH] Group: TestGroup1() exit with code: EXIT_SUCCESS (0)
```

# SA_UTH_GPB / SA_UTH_GPE
**SA_UTH_GPB ** and **SA_UTH_GPE** are two macros to _manually_ define a group **start** and **end** bounds without the need of an interface function.
```cpp
SA_UTH_GPB(TestManualGroup);

SA_UTH_EQ(4, 4);

SA_UTH_GPE();
```

# Nested Groups
UTH group tool also allows the creation of **nested** (or **sub**) groups with _nested calls_ of either SA_UTH_GP or SA_UTH_GPB / SA_UTH_GPE.
```cpp
void TestGroup1()
{
    // Some tests.
    SA_UTH_EQ(4, 5);

    // Create subgroup manually with the name "TestSubGroup".
    SA_UTH_GPB(TestSubGroup);

    SA_UTH_EQ(4, 4);

    SA_UTH_GPE();
}

SA_UTH_GP(TestGroup1())
```
Output with **default** _verbosity_:
```
[SA-UTH] Group: Start TestGroup1()
    [SA-UTH] Failure:  Sa::UTH::Equals(4, 5) -- l:<line>
    [SA-UTH] Group: Start TestSubGroup()
        [SA-UTH] Success:  Sa::UTH::Equals(4, 4) -- l:<line>
    [SA-UTH] Group: TestSubGroup() exit with code: EXIT_SUCCESS (0)
[SA-UTH] Group: TestGroup1() exit with code: EXIT_FAILURE (1)
```

# Callbacks
The user can add **custom behaviors** by using [_Groups Callbacks_](GroupsCB) on group starts/ends.

# More Examples
Check [_main_groups.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Groups/main_groups.cpp) for example of use.