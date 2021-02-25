# TitleCB(_funcDecl, _lineNum)
**TitleCB** is the first _callback_ called to output one test title name.

It can be simply set through **UTH::TitleCB** and has for arguments:
- _const std::string&_ _funcDecl: The declaration of the function on call.
- _unsigned int_ _lineNum: The line where the test is called.

## Example:
```cpp
void MyFunc(int _x, int _y);
void MyTitleCB(const std::string& _funcDecl, unsigned int _lineNum);

int main()
{
    // Set callback.
    UTH::TitleCB = MyTitleCB;

    int i = 4;
    int j = 8;
    UTH_SFUNC_TEST(MyFunc(i, j)) // line 11.

    return UTH::exit;
}
```
UTH::TitleCB will be called with the values:
- _funcDecl: "MyFunc(i, j)"
- _lineNum: 5

## Value
The **default** value of UTH::TitleCB is _UTH::Internal::DefaultTitleCB_.

# Examples
Check [_main_callbacks.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Callbacks/main_callbacks.cpp) for example of use.