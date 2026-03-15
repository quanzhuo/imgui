cmake_minimum_required(VERSION 3.16)
project(imgui_example_glfw_metal CXX OBJCXX)

if(NOT APPLE)
    message(FATAL_ERROR "example_glfw_metal is Apple (macOS)-only.")
endif()

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "" FORCE)
endif()

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../")

# vcpkg: vcpkg install glfw3
find_package(glfw3 CONFIG REQUIRED)

add_executable(example_glfw_metal
    main.mm
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/backends/imgui_impl_glfw.cpp
    ${IMGUI_DIR}/backends/imgui_impl_metal.mm
)

target_include_directories(example_glfw_metal PRIVATE
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
)

target_link_libraries(example_glfw_metal PRIVATE
    glfw
    "-framework Metal"
    "-framework MetalKit"
    "-framework QuartzCore"
    "-framework Cocoa"
    "-framework Foundation"
)
