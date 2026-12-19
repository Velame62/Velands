We are beginning development of Velands.

First, inspect the entire existing repository, including:

- AGENTS.md
- Cargo.toml
- src/
- tests/
- README.md
- Any existing architecture documentation

DO NOT MODIFY ANY FILES YET.

I want you to evaluate the current project foundation.

Your tasks:

1. Identify the existing architecture and directory structure.
2. Identify missing files or module declarations.
3. Check whether the project currently compiles.
4. Identify architectural problems that could cause difficulties when supporting Windows, Android, and WebAssembly.
5. Propose clear responsibilities for every engine module.
6. Define how modules should communicate with each other.
7. Identify which dependencies will eventually be necessary and which should be avoided for now.
8. Propose an implementation roadmap divided into small, independently testable tasks.

Important technical decisions:

- The engine will use a CPU-based 3D software rasterizer.
- The renderer must remain independent of the display backend.
- The ASCII framebuffer must be independent of the operating system.
- Shared engine code must remain portable.
- We are building the engine before gameplay.

Do not implement the renderer, game loop, world, or other systems yet.

At the end, provide:

- Your assessment of the current project.
- Any problems found.
- Your proposed module contracts.
- The first implementation task you recommend.

Wait for my approval before modifying anything.
