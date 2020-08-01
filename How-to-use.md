## Maybe Monad
The [maybe](https://github.com/Wmbat/monads/blob/master/include/monads/maybe.hpp) monad mostly behaves in the same way 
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

## Either Example

The **either** monad is used to return one of two possible values, usually an error or the normal value if no errors are
encountered.
```cpp
namespace fs = std::filesystem;

// The either monad will either have an error_code or a boolean value
either<std::error_code, std::string> is_file(const fs::path& path)
{
    if(std::error_code ec; !fs::exists(path, ec))
    {
        // If the path doesn't exists, return the error code.
        return monad::make_left(ec); 
    }

    if(std::error_code ec; !fs::is_regular_file(path, ec))
    {
        return monad::make_left(ec); 
    }

    std::ifstream file(path);
    if(!file.is_open())
    {
        return monad::make_left(std::error_code{});
    }

    using file_it = std::istreambuf_iterator<char>;

    // We return a string holding the contents of the file.
    monad::make_right(std::string{file_it{file}, file_it{}});
}

auto main() -> int
{
    auto result = is_file(fs::path{"my_file.txt"})
    // We print out the data if our either monad has the right value.
    .right_map([&](std::string data) -> int {
        std::cout << data << std::endl;
        return 10;
    });

    if(result.is_right())
    {
        return result.right().value();
    }
    else
    {
        return 0;
    }
}
```

## Handling code that may throw

If you have to use a function or construct an object that may throw. You may wrap the throwing constructor or function
as follows.
```cpp
auto main() -> int
{
    // The "try_wrap" function will return an "either<std::exception, std::vector<int>>" 
    // type in this case. It will hold a "std::exception" if an exception was thrown
    // during the creation of the vector, otherwise it will return the vector constructed
    // in the "try_wrap" function.
    const std::vector<int> result = monad::try_wrap<std::exception>([]{
        return std::vector<int>{{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}};
    }).left_map([](const auto&){
        // we transform the exception into an empty vector and return it.
        return std::vector<int>{}; // Doesn't throw.
    })
    // And finaly, we join the monad to "merge" the two possible outcomes into one.
    // We either have an empty vector if an error occured, or we have a vector containing
    // the numbers between 0 and 9.
    .join(); 

    return std::accumulate(result.begin(), result.end(), 0);
}
```
