cmake_minimum_required(VERSION 3.17)
project(Code)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

set(CMAKE_INCLUDE_CURRENT_DIR ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets OpenGL OpenGLWidgets)

include_directories(.)

add_executable(Code
        main.cpp
        mainview.cpp
        mainview.h
        mainwindow.cpp
        mainwindow.h
        model.cpp
        model.h
        resources.qrc
        user_input.cpp
        vertex.cpp
        vertex.h
        shaders/vertshader.glsl
        shaders/fragshader.glsl)

target_link_libraries(Code Qt6::Widgets Qt6::OpenGL Qt6::OpenGLWidgets)
