cmake_minimum_required(VERSION 3.20)

project(
    hello_world
    VERSION 1.0
    LANGUAGES CXX
)

add_executable(hello main.cpp)

target_compile_features(hello PRIVATE cxx_std_20)

target_compile_options(
    hello
    PRIVATE
        -Wall
        -Wextra
        -Wpedantic
)