The **maybe** monad mostly behaves in the same way 
than a [std::optional](https://en.cppreference.com/w/cpp/utility/optional) with the addition of the `map` functions. 
Below are examples displaying how to use the monad.

```cpp
auto above_half() -> maybe<int>
{
    const int val = rand() % 100; // Don't do this at home ;)
    if(val > 50)
    {
        // The "make_maybe" functions allows the user to create a maybe monad by simply
        // passing a value. It would be equivalent to "maybe<int>{val}"
        return monad::make_maybe(val);
    }
    else
    {
        // "none" is a shorthand to create an empty maybe monad
        return monad::none;
    }
}

auto main() -> int
{
    // The "map" function is only called if the monad has a value. you can use it to
    // apply transformations to the potential value held in the monad. The "map" function
    // return a new maybe monad of type "maybe<float>" in this case.
    const auto result = above_half().map([](int val) -> float { 
        
        // We turn the int value between 51 and 100 to a floating point value between
        // 0.51f and 1.00f
        return static_cast<float>(val) / 100.0f; 
    });

    // The "maybe" monad overloads the bool operator. It is equivalent to writing
    // "result.has_value()"
    if(result)
    {
        // You may access the value contained within the monad through the "value()" 
        // functions. The function doesn't throw if there is not a value. It is up to 
        // the user to make sure a value is present. NB: it has an assert for debug mode.
        if(result.value() >= 0.75f)
        {
            return 10;
        }
        else
        {
            return 5;
        }
    }
    else
    {
        return 0;
    } 
}
```

Another example displaying more features
```cpp
auto square_a_float(float value) -> maybe<float>
{
    if(value < 0.0f)
    {
        return monad::none;
    }
    else
    {
        return monad::make_maybe(std::sqrt(value)); 
    }
}

auto main() -> int
{
    // We can cast the float to a uint32_t through the "map" function
    // The trasformation is only applied if the maybe monad contains a value
    auto result = square_a_float(4.0f).map([](float value){
        return static_cast<uint32_t>(value);
    });

    // We can ask the monad to give us the contained value if it has one, or a 
    // default value. 
    return result.value_or(0u);
}
```

Objects may also be created in-place in the monad
```cpp
class vec3
{
public:
    vec3() = default;
    vec3(float x, float y, float z) : m_x{x}, m_y{y}, m_z{z} {}

private:
    float m_x{0.0f};
    float m_y{0.0f};
    float m_z{0.0f};
};

auto main() -> int
{
    const monad::maybe<vec3> maybe_vec{std::in_place, 10, 10, 10};

    return 0;
}
```
