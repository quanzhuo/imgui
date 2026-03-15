cmake_minimum_required(VERSION 3.16)
project(imgui_example_allegro5 CXX)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "" FORCE)
endif()

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../")

# vcpkg: vcpkg install allegro5
find_package(allegro5 CONFIG REQUIRED)

add_executable(example_allegro5
    main.cpp
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/backends/imgui_impl_allegro5.cpp
)

target_include_directories(example_allegro5 PRIVATE
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
    ${CMAKE_CURRENT_SOURCE_DIR}   # for imconfig_allegro5.h
)

# Allegro5 doesn't support 16-bit vertex indices; the custom imconfig switches
# Dear ImGui to use 32-bit indices. See imconfig_allegro5.h in this directory.
target_compile_definitions(example_allegro5 PRIVATE
    IMGUI_USER_CONFIG="imconfig_allegro5.h"
)

target_link_libraries(example_allegro5 PRIVATE
    allegro::allegro
    allegro::allegro_primitives
)
