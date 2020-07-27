The library uses [CMake](https://cmake.org/) for its build system. All examples showed to import the library into a
project will be CMake based.

## Using `Git Submodule`

If your project uses [CMake](https://cmake.org/). You may add the project as a [Git
submodule](https://www.atlassian.com/git/tutorials/git-submodule).
```sh
git submodule add https://github.com/Wmbat/monads external_dependencies
```

Then add the following lines in your `CMakelists.txt`
```cmake
add_subdirectory(external_dependencies/monads)
```

and
```cmake
target_link_libraries(your_project PUBLIC monads::monads)
```

## Using `CPM.cmake`

If you wish to use the [CPM.cmake](https://github.com/TheLartians/CPM.cmake) package manager for `CMake`, you will first
need to fetch the `CPM.cmake` file from their github repository. It may be done directly through cmake using the
following commands:
```cmake
cmake_minimum_required( VERSION 3.14...3.17 FATAL_ERROR )

set(CPM_DOWNLOAD_LOCATION "${CMAKE_BINARY_DIR}/cmake/CPM.cmake")
set(CPM_DOWNLOAD_VERSION 0.27)

if(NOT (EXISTS ${CPM_DOWNLOAD_LOCATION} AND CPM_VERSION STREQUAL CPM_DOWNLOAD_VERSION))
    message(STATUS "Downloading CPM.cmake")
    file(DOWNLOAD https://github.com/TheLartians/CPM.cmake/releases/download/v${CPM_DOWNLOAD_VERSION}/CPM.cmake ${CPM_DOWNLOAD_LOCATION})
endif()

include(${CPM_DOWNLOAD_LOCATION})
```

If you already have `CPM.cmake` setting or you've just set it up with the example above. You only need to include this
command
```cmake
CPMAddPackage(
    NAME monads
    GITHUB_REPOSITORY Wmbat/monads
    GIT_TAG master
    OPTIONS
        "BUILD_TESTS OFF"
)
```

and finally, you will have to link the library against your project
```cmake 
target_link_libraries(your_project PUBLIC monads::monads)
```

