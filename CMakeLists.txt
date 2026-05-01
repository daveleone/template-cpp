cmake_minimum_required(VERSION 3.20)

project(my-project VERSION 1.0)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED True)

add_executables(${PROJECT_NAME} src/main.cpp)