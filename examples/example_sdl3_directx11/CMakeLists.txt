cmake_minimum_required(VERSION 3.16)
project(imgui_example_sdl3_directx11 CXX)

if(NOT WIN32)
    message(FATAL_ERROR "example_sdl3_directx11 is Windows-only.")
endif()

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "" FORCE)
endif()

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../")

# vcpkg: vcpkg install sdl3
find_package(SDL3 CONFIG REQUIRED)

add_executable(example_sdl3_directx11
    main.cpp
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/backends/imgui_impl_sdl3.cpp
    ${IMGUI_DIR}/backends/imgui_impl_dx11.cpp
)

target_include_directories(example_sdl3_directx11 PRIVATE
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
)

# d3d11 and dxgi are part of the Windows SDK – no vcpkg package needed.
target_link_libraries(example_sdl3_directx11 PRIVATE
    $<TARGET_NAME_IF_EXISTS:SDL3::SDL3main>
    $<IF:$<TARGET_EXISTS:SDL3::SDL3>,SDL3::SDL3,SDL3::SDL3-static>
    d3d11
    dxgi
)
