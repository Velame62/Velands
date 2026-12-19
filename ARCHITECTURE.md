Velands Architecture

Project Overview

Velands is a modular 3D ASCII game engine written in Rust.

The engine is intended to support Windows, Android, and WebAssembly.

Core Architecture

Engine

Responsible for application lifecycle, configuration, and the main game loop.

Renderer

Responsible for converting 3D scene information into an ASCII framebuffer.

Platform

Responsible for platform-specific display, window, and system functionality.

Input

Responsible for receiving input and converting it into engine actions.

World

Responsible for world data, coordinates, terrain, and procedural generation.

Rendering Pipeline

The planned rendering pipeline:

1. Receive 3D geometry.
2. Transform geometry into camera space.
3. Project geometry onto the screen.
4. Rasterize geometry.
5. Perform depth testing.
6. Calculate lighting.
7. Convert brightness into ASCII characters.
8. Output the final framebuffer.

Design Principles

- Keep modules independent.
- Separate rendering from platform functionality.
- Keep shared code cross-platform.
- Minimize unnecessary dependencies.
- Prefer reusable buffers and efficient memory management.
- Test individual systems independently.

Development Priority

The engine will be developed before gameplay.

Initial milestones:

1. Application lifecycle and game loop.
2. Framebuffer.
3. 3D mathematics.
4. Camera.
5. Software rasterizer.
6. ASCII rendering.
7. Platform integration.
8. World foundation.
