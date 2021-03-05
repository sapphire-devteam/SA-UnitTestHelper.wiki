# UTH::ToString
UTH::ToString is the method used by macros to output a **param** as a _string_.\
UTH provides a **default implementation** that tries to call the method **ToString** from an element if there is one (pseudo code):

```cpp
template <typename T>
std::string UTH::ToString(const T& _elem)
{
    if <has_member_ToString>
        return _elem.ToString();
    else
        return "";
}
```

Thus, if the method ToString is already defined within the class, it will be **automatically called**:

```cpp
class MyClass
{
    int value;
    std::string ToString() const { return std::to_string(value); }
};
```

If such a method is not provided, no output string will be output during testing (which makes test debugging harder).

## Template Specialization

If the class element **doesn't implement** such a method and you wish to **not implement** it **inside** your class, you just need to implement a **template specialization** of UTH::ToString above the tests:

```cpp
// Vec2.hpp
struct Vec2
{
    float x = 0.0f;
    float y = 0.0f;

    static bool Equals(const Vec2& _v1, const Vec2& _v2)
    {
        return _v1.x == _v2.x && _v1.y == _v2.y;
    }
};


// main.cpp
#include "Vec2.hpp"

// Template specialization
template <>
std::string UTH::ToString<Vec2>(const Vec2& _elem)
{
    return "X: " + std::to_string(_elem.x) + "\tY: " + std::to_string(_elem.y);
}

int main()
{
    SA_UTH_INIT();

    Vec2 v1{ 1.0f, 2.0f };
    Vec2 v2{ 3.0f, 5.0f };

    SA_UTH_SF(Vec2::Equals, v1, v2);

    SA_UTH_EXIT()
}
```

Output in **default** _verbosity_:

```
[SA-UTH] Failure: Vec2::Equals(v1, v2) -- l<line>
v1
X: 1.000000    Y: 2.000000
v2
X: 3.000000    Y: 5.000000
```

# UTH::Stringizer

For **advanced** ToString implementation, the use of ToString template method specialization is **not enough**. That's what **UTH::Stringizer** is useful for.\
UTH::Stringizer is the implementation called by ToString _under the hood_, which allows the use of **template class specialization**.\
The implementation is defined by a **static** method _Value()_:
```cpp
template <>
class Stringizer<MyClass>
{
public:
    static std::string Value(const MyClass& _elem)
    {
        // implementation.
    }
};
```

## When to use ToString vs Stringizer

For a basic implementation, ToString should be enough, but in some complex cases (such as ToString partial template specialization), the use of Stringizer is required:

### Limitation of ToString Specialization:
```cpp
template <typename T>
struct Vec2
{
    T x;
    T y;
};

// Does not compile: partial template specialization not allowed.
// template<typename T>
// std::string UTH::ToString(const Vec2<T>& _elem)

// Does not support Vec2<double>.
template <>
std::string UTH::ToString(const Vec2<float>& _elem)
{
    return "X: " + std::to_string(_elem.x) + "\tY: " + std::to_string(_elem.y);
}


UTH::ToString(MyVec2Float);
UTH::ToString(MyVec2Double); // Vec2<double> not supported.
```

### Stringizer implementation:
```cpp
template <typename T>
class Stringizer<Vec2<T>>
{
public:
    static std::string Value(const Vec2<T>& _elem)
    {
        return "X: " + std::to_string(_elem.x) + "\tY: " + std::to_string(_elem.y);
    }
};

// under the hood call to Stringizer<Vec2<T>>.
UTH::ToString(MyVec2Float);
UTH::ToString(MyVec2Double); // Supported.
```

# More Examples
- [main_success.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Success/main_success.cpp) for ToString example. 
- [main_failure.cpp](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/Failure/main_failure.cpp) for Stringizer implementation (not requiered) example.
- See [SA-Maths](https://github.com/sapphire-devteam/SA-Maths) for Stringizer (required) implementation:
  * [Vector3 declaration](https://github.com/sapphire-devteam/SA-Maths/blob/main/Include/SA-Maths/Space/Vector3.hpp#L683)
  * [Vector3 definition](https://github.com/sapphire-devteam/SA-Maths/blob/main/Include/SA-Maths/Space/Vector3.inl#L485)