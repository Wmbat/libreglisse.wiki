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
