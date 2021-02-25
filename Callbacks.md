UTH output can be fully defined by the user through the use of **callbacks**.

# UTH::UserData
UTH::UserData is a **static void\*** pointer to grant the user access to custom data inside _callbacks_.

# UTH::TitleCB(string _funcDecl, unit _lineNum)
TitleCB is the first _callback_ called to output one test title name. _funcDecl is the declaration of the function and _lineNum the line where the test is called.\
\
Example:
```cpp
void MyFunc(int _x, int _y);

int i = 4;
int j = 8;
UTH_SFUNC_TEST(MyFunc(i, j)) // line 5.
```
UTH::TitleCB will be called with the values:
- _funcDecl: "MyFunc(i, j)"
- _lineNum: 5

# Examples
Check [_main_callbacks.cpp_](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Callbacks/main_callbacks.cpp) for example of use.