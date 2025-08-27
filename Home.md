Home (Main Wiki Page)
The main wiki page should be a high-level overview. It's the first thing visitors will see, so it should quickly explain what WOFL IDE is and why they should care.

WOFL IDE: The Ruthlessly Minimal IDE

WOFL IDE is a lightweight, high-performance Integrated Development Environment (IDE) built for developers who prioritize speed, simplicity, and a distraction-free coding experience. It's designed to be a personal, "third-arm" tool that you can master completely, rather than a bloated, feature-heavy application you barely know.

Key Features:

Blazing Fast: Starts in milliseconds, uses minimal memory and disk space.

Zero Dependencies: Built from scratch using pure Win32 API on Windows and SDL2 on Linux.

Keyboard-First: Designed for a mouse-optional, keyboard-driven workflow.

Customizable: Extend the IDE with a modular Plugin System and personalize it with the Theme System.

Built-in Tools: Includes essential features like syntax highlighting, a command palette, an integrated console, and basic Git integration.

Getting Started:

[Building WOFL IDE](https://www.google.com/search?q=%23&authuser=1)

[Using WOFL IDE](https://www.google.com/search?q=%23&authuser=1)

[Extending WOFL IDE](https://www.google.com/search?q=%23&authuser=1)

[Contributing](https://www.google.com/search?q=%23&authuser=1)

Building WOFL IDE
This page will provide detailed instructions for building the IDE on different platforms. It pulls information from both the README files you shared.

Building from Source

WOFL IDE is designed for a fast, simple build process. The entire core application can be compiled in just a few seconds.

On Windows
Prerequisites:

MSVC (Microsoft Visual C++) compiler. We recommend installing the Visual Studio Build Tools.

Windows SDK.

Build Process:

Open the x64 Native Tools Command Prompt.

Navigate to the root directory of the project.

Run the build.bat script.

This will produce the wofl-ide.exe executable in the dist/ directory.

On Linux
Prerequisites:

SDL2 Libraries: You will need libsdl2-dev and libsdl2-ttf-dev.

Fonts: Ensure DejaVu or Liberation fonts are installed on your system.

C Compiler: A C99-compatible compiler like GCC.

Troubleshooting:

If you encounter missing SDL2 libraries, check for them using:

Bash

pkg-config --exists sdl2 sdl2_ttf && echo "SDL2 found" || echo "SDL2 missing"
To install on Ubuntu/Debian:

Bash

sudo apt install libsdl2-dev libsdl2-ttf-dev
Extending WOFL IDE
This page can describe how users can customize the IDE by adding themes and plugins, using the details from Just_when_you_thought_you_were_done.md and plugins_i'd_like.md.

The Theme System
WOFL IDE's theme system allows you to completely customize the colors of the user interface and syntax highlighting. Themes are stored as simple text files with a .theme extension in the AppData/Roaming/WoflIDE/themes/ directory.

Theme File Format:

Create a .theme file with the following R,G,B format:

Ini, TOML

name=My Theme
author=Your Name

bg=30,30,30
fg=220,220,220
selection_bg=50,80,120

syntax_keyword=86,156,214
syntax_string=206,145,120
syntax_comment=106,153,85
syntax_number=181,206,168
You can then apply a theme using the Themes menu or the command palette.

The Plugin System
The plugin system is designed to be lightweight and modular. Plugins can add new syntax highlighting languages or new features like Git integration.

Available Plugins:

Syntax Highlighting: C++, Assembly, CSV

Git Integration: Adds basic Git commands like initialize, commit, and auto-commit.

File Utilities: Resonant search.

How to Install:

This section needs to be fleshed out with instructions for installing new plugins. It would be helpful to have a folder structure for plugins and an example of how the IDE loads them.

Next Steps