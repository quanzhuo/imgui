# Dear ImGui CMake Integration

This repository now provides a top-level CMake build that is intentionally modular:

- Core Dear ImGui library always available.
- Backend targets are opt-in and disabled by default.
- No backend pair is hardcoded in the root build.

## Configure and Build

```sh
cmake -S . -B build/imgui
cmake --build build/imgui --config Release
```

This builds the core `imgui` library from:

- `imgui.cpp`
- `imgui_draw.cpp`
- `imgui_tables.cpp`
- `imgui_widgets.cpp`

## Enable Backends

Backend targets are only created when enabled:

```sh
cmake -S . -B build/imgui ^
  -DIMGUI_BUILD_BACKENDS=ON ^
  -DIMGUI_BACKEND_NULL=ON ^
  -DIMGUI_BACKEND_GLFW=ON ^
  -DIMGUI_BACKEND_OPENGL3=ON
```

Available options include:

- Generic: `IMGUI_BACKEND_NULL`, `IMGUI_BACKEND_GLFW`, `IMGUI_BACKEND_GLUT`, `IMGUI_BACKEND_ALLEGRO5`, `IMGUI_BACKEND_OPENGL2`, `IMGUI_BACKEND_OPENGL3`, `IMGUI_BACKEND_SDL2`, `IMGUI_BACKEND_SDL3`, `IMGUI_BACKEND_SDLRENDERER2`, `IMGUI_BACKEND_SDLRENDERER3`, `IMGUI_BACKEND_SDLGPU3`, `IMGUI_BACKEND_VULKAN`, `IMGUI_BACKEND_WGPU`
- Windows only: `IMGUI_BACKEND_WIN32`, `IMGUI_BACKEND_DX9`, `IMGUI_BACKEND_DX10`, `IMGUI_BACKEND_DX11`, `IMGUI_BACKEND_DX12`
- Apple only: `IMGUI_BACKEND_METAL`, `IMGUI_BACKEND_OSX`
- Android only: `IMGUI_BACKEND_ANDROID`

Some backends require external SDKs and include paths to be available in your own project/toolchain.

## Install and Use from Another CMake Project

Install:

```sh
cmake -S . -B build/imgui -DIMGUI_INSTALL=ON
cmake --build build/imgui --config Release
cmake --install build/imgui --config Release
```

Consume:

```cmake
find_package(imgui CONFIG REQUIRED)
target_link_libraries(your_target PRIVATE imgui::imgui)
```

If backend targets were enabled when installing, they are exported as `imgui::imgui-backend-*`.
