The Plugin System
The WOFL IDE plugin system is a core component of its extensible philosophy. It allows the IDE to remain blazing fast and ruthlessly minimal by keeping non-essential features separate from the core executable. The system is designed to be a clean, modular API that allows anyone to extend the IDE's functionality without touching the core codebase.

Plugin Types
Plugins in WOFL IDE generally fall into two categories:

Syntax Highlighting: These plugins add support for new programming languages. They are essential for bringing WOFL IDE's core functionality to new domains.

Examples: C++, Assembly, CSV

Utility Plugins: These plugins add new features that enhance the development workflow.

Examples:

Git Integration: Adds basic Git commands like initialize, commit, and auto-commit directly within the IDE.

File Utilities: Adds functionality like "resonant search," a quick local file search.

How Plugins Work
The plugin system is based on a clean, modular architecture. Each plugin is likely a separate file that the IDE loads at runtime.

When a plugin is loaded, it registers its commands with the Command Palette and its menu items in the main menu. This means that a new feature, like "Git Commit," can be seamlessly integrated into the IDE's native workflow, accessible via the Plugins > Git menu or the command palette.

Getting Started
To install or create a plugin:

Locate the Plugin Directory: While the exact path is determined by the IDE's architecture, it is likely a plugins/ subdirectory within the wofl-ide roaming data folder.

Download or Create: Place your plugin file in the appropriate directory.

Restart the IDE: WOFL IDE will automatically detect the new plugin and make its features available in the Command Palette and main menu.