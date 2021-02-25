# ResultCB(_pred)
**ResultCB** is the third and last _callback_ called to output one test result.

It can be simply set through **UTH::ResultCB** and has for arguments:
- _bool_ _pred: The predicate from the test.

## Example:
```cpp
void MyFunc(int _x, int _y);
void MyResultCB(bool _pred);

int main()
{
    // Set callback.
    UTH::ResultCB = MyResultCB;

    int i = 4;
    int j = 8;
    UTH_SFUNC_TEST(MyFunc(i, j)) // line 11.

    return UTH::exit;
}
```
UTH::ResultCB will be called with the values:
- _pred: false

## Value
The **default** value of UTH::ResultCB is _UTH::Internal::DefaultResultCB_.

# Examples
Check [_main_callbacks.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Callbacks/main_callbacks.cpp) for example of use.