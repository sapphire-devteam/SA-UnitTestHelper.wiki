# GroupBeginCB(_name)
**GroupBeginCB** is the _callback_ called on group begin.

It can be simply set through **UTH::GroupBeginCB** and has for arguments:
- _const std::string&_ _name: The name of the group that begins.

**GroupBeginCB** is called either by using [_UTH_GROUP_BEGIN(name)_](https://github.com/sapphire-devteam/SA-UnitTestHelper/wiki/Groups#uth_group_begin--uth_group_end) or [_UTH_GROUP_TEST(func)_](https://github.com/sapphire-devteam/SA-UnitTestHelper/wiki/Groups#uth_group_tests)

## Example:
```cpp
void MyGroupBeginCB(const std::string& _name);

void GroupTest1();

int main()
{
    // Set callback.
    UTH::GroupBeginCB = MyGroupBeginCB;

    UTH_GROUP_BEGIN(ManualGroupTest1);
    UTH_GROUP_END();

    UTH_GROUP_TEST(GroupTest1());

    return UTH::exit;
}
```
UTH::GroupBeginCB will be called first with the values:
- _name: "ManualGroupTest1"

And in second with the values:
- _name: "GroupTest1()"

## Value
The **default** value of UTH::GroupBeginCB is _UTH::Internal::DefaultGroupBeginCB _.

# Examples
Check [_main_callbacks.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Callbacks/main_callbacks.cpp) for example of use.