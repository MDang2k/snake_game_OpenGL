# OpenGL Snake Game

A Snake game built with OpenGL (Core Profile 3.3), GLFW, and GLEW — written in C++17 as part of a hands-on game development learning project. All rendering is done through raw OpenGL draw calls, including a custom bitmap font system.

---

## Gameplay Features

- 20x20 grid Snake gameplay
- Custom 5x5 pixel bitmap font renderer for all on-screen text (no external font library)
- GLSL vertex and fragment shaders with per-object color and transform uniforms
- Checkerboard grid background, border tiles, and gradient snake body coloring
- Score display, start screen, and game over screen
- Progressive speed increase every 50 points

---

## Controls

| Key | Action |
|-----|--------|
| Arrow Keys | Move the snake |
| Any key | Start game from the title screen |
| R | Restart after game over |

---

## Requirements

- CMake 3.10+
- A C++17 compiler (MSVC, Clang, or GCC)
- OpenGL 3.3 capable GPU and driver

Third-party libraries (GLFW 3.4 and GLEW) are included under `thirdparty/` and built from source — no separate installation needed.

---

## Build Instructions

### Windows — Visual Studio 2022

```bat
gen_proj_vs2022.bat
```

Then open `build/GameDevelopmentProject.sln` in Visual Studio and build.

### macOS — Xcode

```sh
chmod +x gen_proj_xcode.sh
./gen_proj_xcode.sh
```

Then open `build/GameDevelopmentProject.xcodeproj` in Xcode and build.

### Any Platform — CMake CLI

```sh
mkdir build && cd build
cmake ..
cmake --build .
```

---

## Project Structure

```
Tutorial/
├── source/
│   └── main.cpp          # All game logic and rendering code
├── thirdparty/
│   ├── glfw-3.4/         # Window, context, and input library
│   └── glew/             # OpenGL extension loader
├── CMakeLists.txt
├── gen_proj_vs2022.bat   # Visual Studio 2022 project generator
└── gen_proj_xcode.sh     # Xcode project generator
```

---

## How It Works

All code lives in `source/main.cpp`. On startup the program:

1. Creates an 800x800 GLFW window with an OpenGL 3.3 Core context
2. Initializes GLEW to load OpenGL function pointers
3. Compiles a vertex shader (handles per-quad `uOffset` and `uScale` uniforms) and a fragment shader (handles `uColor` uniform)
4. Uploads a single unit quad to a VAO/VBO — every rectangle on screen (cells, font pixels, border tiles) reuses this same quad with different uniforms
5. Runs a game loop using `std::chrono` for delta time, stepping the snake every 0.15 seconds by default

The bitmap font is defined as a `std::map<char, std::vector<int>>` where each entry is a 5x5 binary grid. Each lit pixel is rendered as a tiny scaled quad.