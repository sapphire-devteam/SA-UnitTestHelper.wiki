# UTH::Random
UTH::Random is a simple template **random generation** tool to be used during unit testing, which returns a number between _min_ **included** and _max_ **excluded**.
```cpp
// Return in range [0, 10[.
UTH::Random<int>(0, 10);

// Return in range [0.0f, 1.0f[.
UTH::Random<float>();

// Random between true/false.
UTH::Random<bool>();
```
