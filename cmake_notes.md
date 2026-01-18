# cmake 笔记

## win上使用boost
1. 下载boost，可以下载源码编译
    - https://www.boost.org/releases/latest/

2. 下载解压好之后，按照如下指令编译&安装
```bash
./bootstrap.bat

./b2.exe toolset=gcc

./b2.exe install
```
- 安装到 C:\Boost 目录下


3. cmake编写
```cmake
cmake_minimum_required(VERSION 3.10)
project(boosttest)

set(CMAKE_CXX_STANDARD 11)
set(ROOT_DIR ${PROJECT_SOURCE_DIR})

list(APPEND CMAKE_PREFIX_PATH "C:/Boost")
find_package(Boost REQUIRED)

message("Boost_INCLUDE_DIRS " "${Boost_INCLUDE_DIRS}")

include_directories(
  ${Boost_INCLUDE_DIRS}
)

message(STATUS "Start to build all source...")
add_executable(main main.cpp)
target_link_libraries(main ${Boost_LIBRARIES})
```
