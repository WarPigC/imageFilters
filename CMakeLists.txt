cmake_minimum_required(VERSION 3.21)
project(ImageFilters CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# compile commands for clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Clang tidy; enable clang tidy in terminal/logs via -DENABLE_CLANG_TIDY=ON when building with preset (without build flag)
#NOTE: enabling it via command would cache it. To remove cache/turn it off, run the same flag but OFF. (-DENABLE_CLANG_TIDY=OFF)
option(ENABLE_CLANG_TIDY "Turn clang-tidy during build" OFF)
if (ENABLE_CLANG_TIDY)
    set(CMAKE_CXX_CLANG_TIDY clang-tidy)
endif()


# Test subdir inclusion
enable_testing()
add_subdirectory(tests)

# Everything under src/ except driver (entry point) is sent into the library
# GLOB_RECURSE searches for files in folders/subfolders, LIB_SOURCES is the list of found files and CONFIGURE_DEPENDS adds/removes items automatically
file(GLOB_RECURSE LIB_SOURCES CONFIGURE_DEPENDS ${CMAKE_SOURCE_DIR}/src/*.cpp)
list(REMOVE_ITEM LIB_SOURCES ${CMAKE_SOURCE_DIR}/src/driver.cpp)

# STATIC makes .o which are actively used and included. The ones who wait to be linked are silently dropped
add_library(imagefilters_core STATIC ${LIB_SOURCES})
# SYSTEM suppresses compiler flags as it's flagged as 'System files'
# Adds Header directories
target_include_directories(imagefilters_core SYSTEM PUBLIC ${CMAKE_SOURCE_DIR}/lib)
target_include_directories(imagefilters_core PUBLIC ${CMAKE_SOURCE_DIR}/include)
target_compile_options(imagefilters_core PRIVATE
    -Wall
    -Wextra
    -Wconversion
    -Wsign-conversion
    -Wshadow
    -Wpedantic
)


add_executable(ImageFilters src/driver.cpp)
target_link_libraries(ImageFilters PRIVATE imagefilters_core)
# params for compiler
target_compile_options(ImageFilters PRIVATE
    -Wall
    -Wextra
    -Wconversion
    -Wsign-conversion
    -Wshadow
    -Wpedantic
)

