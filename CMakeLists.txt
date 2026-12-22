cmake_minimum_required(VERSION 3.20)
project(MyApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(SDL3 REQUIRED)

add_executable(rangi_audio 
    src/main.cpp
)

target_include_directories(rangi_audio PRIVATE include)
target_link_libraries(rangi_audio PRIVATE SDL3::SDL3)

