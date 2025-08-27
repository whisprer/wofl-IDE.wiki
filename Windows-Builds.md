Building on Windows
WOFL IDE is a pure Win32 application on Windows, meaning it has zero dependencies beyond the core Windows API. This makes the build process extremely simple and fast. This page will guide you through compiling the IDE from source.

Prerequisites
To build WOFL IDE on Windows, you only need two things:

MSVC Compiler: The Microsoft Visual C++ compiler is the official tool for building Win32 applications. The easiest way to get it is by installing the Visual Studio Build Tools.

Windows SDK: This is included with the Visual Studio Build Tools and provides the necessary headers and libraries for the Win32 API.

The Build Process
The project includes a simple build.bat script that handles the entire compilation process.

Open the x64 Native Tools Command Prompt for Visual Studio. This is a special command prompt that has all the necessary environment variables set up to run the MSVC compiler.

Navigate to the root directory of the WOFL IDE source code.

Run the build script:

Bash

build.bat
The entire compilation should take only a few seconds. The script will generate a wofl-ide.exe executable in the dist/ directory.

Troubleshooting
If you encounter an error, it's most likely due to a setup issue.

"cl.exe not found": This error means the compiler is not in your system's PATH. Ensure you are using the x64 Native Tools Command Prompt from Visual Studio, as it automatically sets up the correct environment.

"Windows SDK not found": If the compiler can't find Windows headers like <windows.h>, you may not have the Windows SDK component installed with your Visual Studio Build Tools. You can run the Visual Studio Installer to add this component.