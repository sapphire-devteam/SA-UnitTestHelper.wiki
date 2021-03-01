# UTH::UserData
UTH::UserData is a **static void\*** pointer to grant the user access to custom data inside _callbacks_. It can simply be set from UTH::UserData, and get by using **UTH::GetUserData\<T\>()** like this:
```cpp
void MyCallback(...)
{
    MyUserData& myData = UTH::GetUserData<MyUserData>();
    // Callback implementation.
}

int main()
{
    SA_UTH_INIT();

    MyUserData myData;
    UTH::UserData = &myData;

    // Set Callbacks
    UTH::<CallbackName> = MyCallback;

    // Run tests.

    SA_UTH_EXIT()
}
```

## More Examples
Check [main_callbacks.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Callbacks/main_callbacks.cpp) for example of use.