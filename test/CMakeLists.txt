set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(flexitimerTest flexitimerTest.cpp)
target_link_libraries(
    flexitimerTest
    PRIVATE
    flexitimer
    GTest::gtest
    GTest::gtest_main
)

include(GoogleTest)
gtest_discover_tests(flexitimerTest)
