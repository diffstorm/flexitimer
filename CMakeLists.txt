#
# Flexitimer library cmake
# Copyright (c) 2010 Eray Ozturk <erayozturk1@gmail.com>
#
cmake_minimum_required(VERSION 3.14)
project(FlexiTimerLibrary LANGUAGES C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

option(FLEXITIMER_MAX_TIMERS_OPTION "Set the maximum number of timers" ON)
if(FLEXITIMER_MAX_TIMERS_OPTION)
    set(FLEXITIMER_MAX_TIMERS 10 CACHE STRING "Maximum number of timers")
    add_definitions(-DFLEXITIMER_MAX_TIMERS=${FLEXITIMER_MAX_TIMERS})
endif()

option(FLEXITIMER_BUILD_EXAMPLES "Build POSIX examples" ${UNIX})

# Add the library
add_library(flexitimer STATIC src/flexitimer.c)
set_target_properties(flexitimer PROPERTIES C_EXTENSIONS OFF)
target_include_directories(flexitimer PUBLIC ${PROJECT_SOURCE_DIR}/include)

# Add the examples subdirectory (examples use POSIX unistd.h/pthread.h)
if(FLEXITIMER_BUILD_EXAMPLES)
    add_subdirectory(examples)
endif()

# Add the unit tests
enable_testing()
find_package(GTest QUIET)
if(NOT GTest_FOUND)
    include(FetchContent)
    FetchContent_Declare(
        googletest
        URL https://github.com/google/googletest/archive/refs/tags/v1.15.2.zip
    )
    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(googletest)
endif()
add_subdirectory(test)
