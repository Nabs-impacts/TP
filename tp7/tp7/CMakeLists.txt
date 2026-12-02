cmake_minimum_required(VERSION 3.25)
project(uincampus_tp7 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(uincampus_core src/carte_campus.cpp)
target_include_directories(uincampus_core PUBLIC include)
target_compile_options(uincampus_core PUBLIC -Wall -Wextra -Wpedantic)

add_executable(tp7 app/main.cpp)
target_link_libraries(tp7 PRIVATE uincampus_core)
