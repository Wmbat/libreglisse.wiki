The **try_wrap** function allows to take a function that may throw an exception and turn in into a **result** monad.

```cpp
auto main() -> int
{
    // The "try_wrap" function will return an "either<std::exception, std::vector<int>>" 
    // type in this case. It will hold a "std::exception" if an exception was thrown
    // during the creation of the vector, otherwise it will return the vector constructed
    // in the "try_wrap" function.
    const std::vector<int> result = monad::try_wrap<std::exception>([]{
        return std::vector<int>{{0, 1, 2, 3, 4, 5, 6, 7, 8, 9}};
    }).map_error([](const auto&){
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
