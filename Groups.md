UTH allows the creation of **group of tests**: UTH::Group.
A group has its own exit code: _localExit_.

# UTH_GROUP_TESTS
The easiest way to run a **group of test** is to use **UTH_GROUP_TESTS**, which takes a function as parameters.
```cpp
void TestGroup1()
{
    // Some tests.
    UTH_EQUALS_TEST(4, 4);
    UTH_EQUALS_TEST(3, 3)
}

UTH_GROUP_TESTS(TestGroup1())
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
# UTH_GROUP_BEGIN / UTH_GROUP_END
**UTH_GROUP_BEGIN** and **UTH_GROUP_END** are two macros to _manually_ define a group **start** and **end** bounds without the need of an interface function.
```cpp
UTH_GROUP_BEGIN(TestManualGroup);

UTH_EQUALS_TEST(4, 4);

UTH_GROUP_END();
```
# Nested Groups
UTH group tool also allows the creation of **nested** (or **sub**) groups with _nested calls_ of either UTH_GROUP_TESTS or UTH_GROUP_BEGIN / UTH_GROUP_END.
```cpp
void TestGroup1()
{
    // Some tests.
    UTH_EQUALS_TEST(4, 5);

    // Create subgroup manually with the name "TestSubGroup".
    UTH_GROUP_BEGIN(TestSubGroup);

    UTH_EQUALS_TEST(4, 4);

    UTH_GROUP_END();
}

UTH_GROUP_TESTS(TestGroup1())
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
The use of **Groups** can be defined by the user by using [_Callbacks_](Callbacks).
## GroupBeginCB
Thrown on group begin.
## GroupEndCB
Thrown on group end.
# Examples
Check [_main_groups.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Groups/main_groups.cpp) for example of use.