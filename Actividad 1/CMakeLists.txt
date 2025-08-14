cmake_minimum_required (VERSION 3.15)
project (cache_effects)

set (CMAKE_CXX_STANDARD 17)
set (CMAKE_CXX_STANDARD_REQUIRED TRUE)
set (CMAKE_CXX_EXTENSIONS FALSE)

add_compile_options (-Wall -Wextra -Wpedantic -march=native)

if (CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    add_compile_options(-fno-vectorize)
elseif (CMAKE_CXX_COMPILER_ID MATCHES "GNU")
    add_compile_options(-fno-tree-vectorize)
endif()

set (CMAKE_INTERPROCEDURAL_OPTIMIZATION FALSE)

add_executable (cache cache.cpp)

add_custom_command (OUTPUT data.csv COMMAND cache > data.csv DEPENDS cache)
add_custom_target (data DEPENDS data.csv)

add_custom_command (OUTPUT plot.png COMMAND ${CMAKE_SOURCE_DIR}/plot.py data.csv plot.png DEPENDS ${CMAKE_SOURCE_DIR}/plot.py data.csv)
add_custom_target (plot DEPENDS plot.png)

