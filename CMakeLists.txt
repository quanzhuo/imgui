cmake_minimum_required(VERSION 3.16)

file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/imgui.h" _imgui_version_line REGEX "^#define[ \t]+IMGUI_VERSION[ \t]+\"[0-9]+\\.[0-9]+\\.[0-9]+")
if(_imgui_version_line)
    string(REGEX REPLACE "^#define[ \t]+IMGUI_VERSION[ \t]+\"([0-9]+\\.[0-9]+\\.[0-9]+).*$" "\\1" IMGUI_CMAKE_VERSION "${_imgui_version_line}")
else()
    set(IMGUI_CMAKE_VERSION "0.0.0")
endif()

project(imgui VERSION ${IMGUI_CMAKE_VERSION} LANGUAGES CXX)

include(GNUInstallDirs)

option(IMGUI_BUILD_SHARED "Build Dear ImGui as a shared library." OFF)
option(IMGUI_BUILD_BACKENDS "Enable backend targets (all are OFF by default)." OFF)
option(IMGUI_INSTALL "Enable install/export rules." ON)

set(IMGUI_LIB_TYPE STATIC)
if(IMGUI_BUILD_SHARED)
    set(IMGUI_LIB_TYPE SHARED)
endif()

add_library(imgui ${IMGUI_LIB_TYPE}
    imgui.cpp
    imgui_draw.cpp
    imgui_tables.cpp
    imgui_widgets.cpp
)

add_library(imgui::imgui ALIAS imgui)

target_compile_features(imgui PUBLIC cxx_std_11)
target_include_directories(imgui
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

set_target_properties(imgui PROPERTIES
    OUTPUT_NAME imgui
)

function(imgui_add_backend backend_target backend_source)
    if(NOT IMGUI_BUILD_BACKENDS)
        return()
    endif()

    add_library(${backend_target} ${IMGUI_LIB_TYPE} ${backend_source})
    add_library(imgui::${backend_target} ALIAS ${backend_target})

    target_compile_features(${backend_target} PUBLIC cxx_std_11)
    target_link_libraries(${backend_target} PUBLIC imgui)
    target_include_directories(${backend_target}
        PUBLIC
            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/backends>
            $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
            $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/backends>
    )

    set_target_properties(${backend_target} PROPERTIES
        OUTPUT_NAME ${backend_target}
    )

    if(ARGC GREATER 2)
        target_compile_definitions(${backend_target} PUBLIC ${ARGV2})
    endif()
endfunction()

option(IMGUI_BACKEND_NULL "Build backend target: imgui-backend-null" ${IMGUI_BUILD_BACKENDS})
if(IMGUI_BACKEND_NULL)
    imgui_add_backend(imgui-backend-null backends/imgui_impl_null.cpp)
endif()

option(IMGUI_BACKEND_GLFW "Build backend target: imgui-backend-glfw" OFF)
if(IMGUI_BACKEND_GLFW)
    imgui_add_backend(imgui-backend-glfw backends/imgui_impl_glfw.cpp)
endif()

option(IMGUI_BACKEND_GLUT "Build backend target: imgui-backend-glut" OFF)
if(IMGUI_BACKEND_GLUT)
    imgui_add_backend(imgui-backend-glut backends/imgui_impl_glut.cpp)
endif()

option(IMGUI_BACKEND_ALLEGRO5 "Build backend target: imgui-backend-allegro5" OFF)
if(IMGUI_BACKEND_ALLEGRO5)
    imgui_add_backend(imgui-backend-allegro5 backends/imgui_impl_allegro5.cpp)
endif()

option(IMGUI_BACKEND_OPENGL2 "Build backend target: imgui-backend-opengl2" OFF)
if(IMGUI_BACKEND_OPENGL2)
    imgui_add_backend(imgui-backend-opengl2 backends/imgui_impl_opengl2.cpp)
endif()

option(IMGUI_BACKEND_OPENGL3 "Build backend target: imgui-backend-opengl3" OFF)
if(IMGUI_BACKEND_OPENGL3)
    imgui_add_backend(imgui-backend-opengl3 backends/imgui_impl_opengl3.cpp)
endif()

option(IMGUI_BACKEND_SDL2 "Build backend target: imgui-backend-sdl2" OFF)
if(IMGUI_BACKEND_SDL2)
    imgui_add_backend(imgui-backend-sdl2 backends/imgui_impl_sdl2.cpp)
endif()

option(IMGUI_BACKEND_SDL3 "Build backend target: imgui-backend-sdl3" OFF)
if(IMGUI_BACKEND_SDL3)
    imgui_add_backend(imgui-backend-sdl3 backends/imgui_impl_sdl3.cpp)
endif()

option(IMGUI_BACKEND_SDLRENDERER2 "Build backend target: imgui-backend-sdlrenderer2" OFF)
if(IMGUI_BACKEND_SDLRENDERER2)
    imgui_add_backend(imgui-backend-sdlrenderer2 backends/imgui_impl_sdlrenderer2.cpp)
endif()

option(IMGUI_BACKEND_SDLRENDERER3 "Build backend target: imgui-backend-sdlrenderer3" OFF)
if(IMGUI_BACKEND_SDLRENDERER3)
    imgui_add_backend(imgui-backend-sdlrenderer3 backends/imgui_impl_sdlrenderer3.cpp)
endif()

option(IMGUI_BACKEND_SDLGPU3 "Build backend target: imgui-backend-sdlgpu3" OFF)
if(IMGUI_BACKEND_SDLGPU3)
    imgui_add_backend(imgui-backend-sdlgpu3 backends/imgui_impl_sdlgpu3.cpp)
endif()

option(IMGUI_BACKEND_VULKAN "Build backend target: imgui-backend-vulkan" OFF)
if(IMGUI_BACKEND_VULKAN)
    imgui_add_backend(imgui-backend-vulkan backends/imgui_impl_vulkan.cpp)
endif()

option(IMGUI_BACKEND_WGPU "Build backend target: imgui-backend-wgpu" OFF)
if(IMGUI_BACKEND_WGPU)
    imgui_add_backend(imgui-backend-wgpu backends/imgui_impl_wgpu.cpp)
endif()

if(WIN32)
    option(IMGUI_BACKEND_WIN32 "Build backend target: imgui-backend-win32" OFF)
    if(IMGUI_BACKEND_WIN32)
        imgui_add_backend(imgui-backend-win32 backends/imgui_impl_win32.cpp)
    endif()

    option(IMGUI_BACKEND_DX9 "Build backend target: imgui-backend-dx9" OFF)
    if(IMGUI_BACKEND_DX9)
        imgui_add_backend(imgui-backend-dx9 backends/imgui_impl_dx9.cpp)
    endif()

    option(IMGUI_BACKEND_DX10 "Build backend target: imgui-backend-dx10" OFF)
    if(IMGUI_BACKEND_DX10)
        imgui_add_backend(imgui-backend-dx10 backends/imgui_impl_dx10.cpp)
    endif()

    option(IMGUI_BACKEND_DX11 "Build backend target: imgui-backend-dx11" OFF)
    if(IMGUI_BACKEND_DX11)
        imgui_add_backend(imgui-backend-dx11 backends/imgui_impl_dx11.cpp)
    endif()

    option(IMGUI_BACKEND_DX12 "Build backend target: imgui-backend-dx12" OFF)
    if(IMGUI_BACKEND_DX12)
        imgui_add_backend(imgui-backend-dx12 backends/imgui_impl_dx12.cpp)
    endif()
endif()

if(ANDROID)
    option(IMGUI_BACKEND_ANDROID "Build backend target: imgui-backend-android" OFF)
    if(IMGUI_BACKEND_ANDROID)
        imgui_add_backend(imgui-backend-android backends/imgui_impl_android.cpp)
    endif()
endif()

if(APPLE)
    enable_language(OBJCXX)

    option(IMGUI_BACKEND_METAL "Build backend target: imgui-backend-metal" OFF)
    if(IMGUI_BACKEND_METAL)
        imgui_add_backend(imgui-backend-metal backends/imgui_impl_metal.mm)
    endif()

    option(IMGUI_BACKEND_OSX "Build backend target: imgui-backend-osx" OFF)
    if(IMGUI_BACKEND_OSX)
        imgui_add_backend(imgui-backend-osx backends/imgui_impl_osx.mm)
    endif()
endif()

option(IMGUI_BUILD_EXAMPLES "Build example applications." OFF)
if(IMGUI_BUILD_EXAMPLES)
    add_subdirectory(examples)
endif()

if(IMGUI_INSTALL)
    install(TARGETS imgui
        EXPORT imguiTargets
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    )

    set(_imgui_backend_targets)
    foreach(_target
        imgui-backend-null
        imgui-backend-glfw
        imgui-backend-glut
        imgui-backend-allegro5
        imgui-backend-opengl2
        imgui-backend-opengl3
        imgui-backend-sdl2
        imgui-backend-sdl3
        imgui-backend-sdlrenderer2
        imgui-backend-sdlrenderer3
        imgui-backend-sdlgpu3
        imgui-backend-vulkan
        imgui-backend-wgpu
        imgui-backend-win32
        imgui-backend-dx9
        imgui-backend-dx10
        imgui-backend-dx11
        imgui-backend-dx12
        imgui-backend-android
        imgui-backend-metal
        imgui-backend-osx)
        if(TARGET ${_target})
            list(APPEND _imgui_backend_targets ${_target})
        endif()
    endforeach()

    if(_imgui_backend_targets)
        install(TARGETS ${_imgui_backend_targets}
            EXPORT imguiTargets
            ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
            LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
            RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        )
    endif()

    install(FILES
        imconfig.h
        imgui.h
        imgui_internal.h
        imstb_rectpack.h
        imstb_textedit.h
        imstb_truetype.h
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    )

    file(GLOB _imgui_backend_headers "${CMAKE_CURRENT_SOURCE_DIR}/backends/imgui_impl_*.h")
    install(FILES ${_imgui_backend_headers}
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/backends
    )

    include(CMakePackageConfigHelpers)

    configure_package_config_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/cmake/imguiConfig.cmake.in"
        "${CMAKE_CURRENT_BINARY_DIR}/imguiConfig.cmake"
        INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/imgui"
    )

    write_basic_package_version_file(
        "${CMAKE_CURRENT_BINARY_DIR}/imguiConfigVersion.cmake"
        VERSION ${PROJECT_VERSION}
        COMPATIBILITY SameMajorVersion
    )

    install(EXPORT imguiTargets
        FILE imguiTargets.cmake
        NAMESPACE imgui::
        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/imgui"
    )

    install(FILES
        "${CMAKE_CURRENT_BINARY_DIR}/imguiConfig.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/imguiConfigVersion.cmake"
        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/imgui"
    )
endif()
