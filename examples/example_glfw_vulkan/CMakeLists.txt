# Example usage (vcpkg – preferred):
#   cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=<vcpkg>/scripts/buildsystems/vcpkg.cmake
#   cmake --build build
#
# Example usage (local GLFW source checkout):
#   cmake -S . -B build -DGLFW_DIR=path/to/glfw
#   cmake --build build

cmake_minimum_required(VERSION 3.16)
project(imgui_example_glfw_vulkan C CXX)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "" FORCE)
endif()

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../")

# ── Vulkan ────────────────────────────────────────────────────────────────────
find_package(Vulkan REQUIRED)

# ── GLFW: vcpkg (default) or local source checkout (set GLFW_DIR) ─────────────
if(GLFW_DIR)
    option(GLFW_BUILD_EXAMPLES "Build the GLFW example programs" OFF)
    option(GLFW_BUILD_TESTS    "Build the GLFW test programs"    OFF)
    option(GLFW_BUILD_DOCS     "Build the GLFW documentation"    OFF)
    option(GLFW_INSTALL        "Generate installation target"    OFF)
    add_subdirectory(${GLFW_DIR} glfw_build EXCLUDE_FROM_ALL)
    set(GLFW_TARGET glfw)
    # GLFW source ships Vulkan headers under deps/
    include_directories(${GLFW_DIR}/deps)
else()
    # vcpkg: vcpkg install glfw3
    find_package(glfw3 CONFIG REQUIRED)
    set(GLFW_TARGET glfw)
endif()

add_executable(example_glfw_vulkan
    main.cpp
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/backends/imgui_impl_glfw.cpp
    ${IMGUI_DIR}/backends/imgui_impl_vulkan.cpp
)

target_include_directories(example_glfw_vulkan PRIVATE
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
)

target_link_libraries(example_glfw_vulkan PRIVATE
    ${GLFW_TARGET}
    Vulkan::Vulkan
)

