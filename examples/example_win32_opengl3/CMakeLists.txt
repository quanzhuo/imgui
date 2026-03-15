cmake_minimum_required(VERSION 3.16)
project(imgui_example_win32_opengl3 CXX)

if(NOT WIN32)
    message(FATAL_ERROR "example_win32_opengl3 is Windows-only.")
endif()

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "" FORCE)
endif()

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../")

add_executable(example_win32_opengl3
    main.cpp
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/backends/imgui_impl_win32.cpp
    ${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp
)

target_include_directories(example_win32_opengl3 PRIVATE
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
)

# opengl32 and gdi32 are Windows system libraries – no vcpkg package needed.
# The OpenGL 3 function loader is embedded in imgui_impl_opengl3_loader.h.
target_link_libraries(example_win32_opengl3 PRIVATE opengl32 gdi32)
