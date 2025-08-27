Building on Linux
WOFL IDE is designed to be cross-platform, with a dedicated, zero-dependency build for Linux using SDL2. This page will guide you through the process of compiling and running the IDE on your Linux system.

Prerequisites
Before you begin, ensure you have the necessary libraries and tools installed.

SDL2 Libraries: WOFL IDE uses SDL2 for windowing, rendering, and input handling. You will need to install both the core SDL2 library and the SDL2_ttf library.

Fonts: The IDE uses standard system fonts. Ensure either DejaVu or Liberation fonts are installed on your system.

C Compiler: You will need a C99-compatible compiler, such as gcc.

The Build Process
The build process is designed to be as simple as possible, with a single command to compile the entire project.

Open your terminal and navigate to the root directory of the WOFL IDE source code.

Run the following command to compile the IDE:

Bash

gcc -o wofl-ide src/*.c -Isrc/ -lSDL2 -lSDL2_ttf
This command compiles all the .c files in the src directory, links them with the SDL2 libraries, and creates a single wofl-ide executable.

Once the build is successful, you will find the wofl-ide executable in the root directory. You can run it directly:

Bash

./wofl-ide
Troubleshooting
If you encounter issues during the build process, check the following common problems.

Missing SDL2 Libraries: If the build fails with an error about missing SDL2 or SDL2_ttf, you may need to install the development packages. You can check if they are already installed with pkg-config.

Bash

pkg-config --exists sdl2 sdl2_ttf && echo "SDL2 found" || echo "SDL2 missing"
To install them on Ubuntu/Debian-based systems, use:

Bash

sudo apt-get install libsdl2-dev libsdl2-ttf-dev
Font Loading Failures: If the IDE launches but text is not rendered correctly, it's likely a font issue. Ensure you have DejaVu or Liberation fonts installed on your system and that they are in a standard font path (e.g., /usr/share/fonts/).