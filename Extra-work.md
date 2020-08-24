- Finish the port to support build2
- Wait for better C++20 compiler support to merge the **improvement** branch
- Rework the result monad constructors so that by default, it tries to place/construct the value and use a **error_t**
  class for the construction of a error
