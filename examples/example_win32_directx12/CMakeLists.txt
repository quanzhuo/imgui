cmake_minimum_required(VERSION 3.16)
project(imgui_example_win32_directx12 CXX)

if(NOT WIN32)
    message(FATAL_ERROR "example_win32_directx12 is Windows-only.")
endif()

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "" FORCE)
endif()

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../")

add_executable(example_win32_directx12
    main.cpp
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/backends/imgui_impl_win32.cpp
    ${IMGUI_DIR}/backends/imgui_impl_dx12.cpp
)

target_include_directories(example_win32_directx12 PRIVATE
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
)

# d3d12, dxgi, and d3dcompiler are part of the Windows SDK – no vcpkg needed.
target_link_libraries(example_win32_directx12 PRIVATE d3d12 dxgi d3dcompiler)
