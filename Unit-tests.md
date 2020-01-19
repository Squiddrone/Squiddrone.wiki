# Add new unit tests

All unit tests should be stored in the */tests* folder.
To add the tests in CMake, you have to add some informations in */tests/CMakeLists.txt*.

Add the path to your test to the include directories of *package_add_test*:
```cmake
macro(package_add_test TESTNAME)
    add_executable(${TESTNAME} ${ARGN})
    target_include_directories(${TESTNAME} 
        PRIVATE 
            ${CMAKE_CURRENT_SOURCE_DIR} 
            ${CMAKE_SOURCE_DIR}/src
            <<add your pathes here>>
    )
(...)
```

Add the cpps to be build into your test_package:
```cmake
package_add_test(your_test_package path_to_tests/your_test_package_test.cpp)
```

Finally, the package for the code coverage must be added:

```cmake
    SETUP_TARGET_FOR_COVERAGE_LCOV(
        NAME coverage                 
        EXECUTABLE ctest -j ${n_cores} # Executable in PROJECT_BINARY_DIR
        DEPENDENCIES
            << add your test package here>>
    )
```

Complete Example for **thrust_vector**:

```cmake
include(AddGoogleTest)

macro(package_add_test TESTNAME)
    add_executable(${TESTNAME} ${ARGN})
    target_include_directories(${TESTNAME} 
        PRIVATE 
            ${CMAKE_CURRENT_SOURCE_DIR} 
            ${CMAKE_SOURCE_DIR}/src
            ${CMAKE_SOURCE_DIR}/src/types
    )
    target_link_libraries(${TESTNAME} gtest gmock gtest_main)
    add_test(NAME ${TESTNAME} COMMAND ${TESTNAME} --gtest_output=xml:${TESTNAME}.xml)
    set_target_properties(${TESTNAME} PROPERTIES FOLDER "tests")
endmacro()

package_add_test(thrust_vector types/thrust_vector_test.cpp)

if(CODE_COVERAGE)
    SETUP_TARGET_FOR_COVERAGE_LCOV(
        NAME coverage                 
        EXECUTABLE ctest -j ${n_cores} # Executable in PROJECT_BINARY_DIR
        DEPENDENCIES
            thrust_vector
    )
endif(CODE_COVERAGE)
```

# Build the unit tests

Just execute the bash script *build_unittests.sh*.
```console
foo@bar:~/Squiddrone$ ./build_unittests.sh
```
# Run the unit tests

In the console, change to the folder */Squiddrone/squidDrone/build_unittests/tests* and run your newly created test_package:

```console
foo@bar:~/Squiddrone/squidDrone/build_unittests/tests$ ./your_test_package
```

You should see some Output like for example:

```console
foo@bar:~/Squiddrone/squidDrone/build_unittests/tests$ ./your_test_package
[==========] Running 3 tests from 1 test case.
[----------] Global test environment set-up.
[----------] 3 tests from your_test_package
[ RUN      ] your_test_package.test1
[       OK ] your_test_package.test1 (0 ms)
[ RUN      ] your_test_package.test2
[       OK ] your_test_package.test2 (0 ms)
[ RUN      ] your_test_package.test3
[       OK ] your_test_package.test3 (0 ms)
[----------] 3 tests from your_test_package (0 ms total)

[----------] Global test environment tear-down
[==========] 3 tests from 1 test case ran. (0 ms total)
[  PASSED  ] 3 tests.
```
