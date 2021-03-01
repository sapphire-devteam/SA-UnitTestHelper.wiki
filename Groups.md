UTH allows the creation of **group of tests**: UTH::Group.
A group has its own exit code: _localExit_.

# SA_UTH_GROUP
The easiest way to run a **group of test** is to use **SA_UTH_GROUP**, which takes a function as parameters.
```cpp
void TestGroup1()
{
    // Some tests.
    SA_UTH_EQUALS(4, 4);
    SA_UTH_EQUALS(3, 3)
}

SA_UTH_GROUP(TestGroup1())
```
Output with **default** _verbosity_:
```
=== Start TestGroup1() ===

[SA-UTH] Test:  Sa::UTH::Equals(4, 4) -- l:<line>
Success


[SA-UTH] Test:  Sa::UTH::Equals(3, 3) -- l:<line>
Success

=== End TestGroup1() exit with code: EXIT_SUCCESS (0) ===
```
# SA_UTH_GROUP_BEGIN / SA_UTH_GROUP_END
**SA_UTH_GROUP_BEGIN** and **SA_UTH_GROUP_END** are two macros to _manually_ define a group **start** and **end** bounds without the need of an interface function.
```cpp
SA_UTH_GROUP_BEGIN(TestManualGroup);

SA_UTH_EQUALS(4, 4);

SA_UTH_GROUP_END();
```
# Nested Groups
UTH group tool also allows the creation of **nested** (or **sub**) groups with _nested calls_ of either SA_UTH_GROUP or SA_UTH_GROUP_BEGIN / SA_UTH_GROUP_END.
```cpp
void TestGroup1()
{
    // Some tests.
    SA_UTH_EQUALS(4, 5);

    // Create subgroup manually with the name "TestSubGroup".
    SA_UTH_GROUP_BEGIN(TestSubGroup);

    SA_UTH_EQUALS(4, 4);

    SA_UTH_GROUP_END();
}

SA_UTH_GROUP(TestGroup1())
```
Output with **default** _verbosity_:
```
=== Start TestGroup1() ===

[SA-UTH] Test:  Sa::UTH::Equals(4, 5) -- l:<line>
Failure


=== Start TestSubGroup() ===

[SA-UTH] Test:  Sa::UTH::Equals(4, 4) -- l:<line>
Success

=== End TestSubGroup() exit with code: EXIT_SUCCESS (0) ===


=== End TestGroup1() exit with code: EXIT_FAILURE (1) ===
```
# Callbacks
The user can add **custom behaviors** by using [_Groups Callbacks_](GroupsCB) on group starts/ends.

# More Examples
Check [_main_groups.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Groups/main_groups.cpp) for example of use.