# UTH::UserData
UTH::UserData is a **static void\*** pointer to grant the user access to custom data inside _callbacks_. It can simply be set like this:
```cpp
void MyCallback(...)
{
    MyUserData& myData = *reinterpret_cast<MyUserData*>(UTH::UserData);
    // Callback implementation.
}

int main()
{
    MyUserData myData;
    UTH::UserData = &myData;

    // Set Callbacks
    UTH::<CallbackName> = MyCallback;

    // Run tests.

    return UTH::exit;
}
```