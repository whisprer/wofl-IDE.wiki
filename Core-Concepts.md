Core Concepts
WOFL IDE's speed and efficiency are not an accident; they are the result of deliberate architectural choices. The codebase is built around a few core components, each designed to be as fast and lean as possible. Understanding these concepts is key to contributing to and extending the project.

The Gap Buffer
The most critical component for a fast text editor is the data structure it uses to store text. Instead of a traditional array or linked list, WOFL IDE uses a Gap Buffer.

What it is: A single contiguous array of characters with a "gap" in the middle.

How it works: When you move the cursor, the gap moves with it. When you type or paste text, it's inserted directly into the gap, which is incredibly fast because it doesn't require shifting the entire document. When you delete text, the gap expands, swallowing the characters.

Why it's used: This design provides near-instantaneous insertions and deletions, especially in a localized area, which is perfect for a text editor's core function. This is why WOFL IDE can handle large files so efficiently.

The Command Palette
The Command Palette is a central hub for all actions in the IDE, allowing for a keyboard-driven workflow.

Purpose: It's a searchable command menu, invoked with Ctrl+P, that lets you execute any command without using the mouse or navigating through nested menus.

Functionality: It provides a fuzzy search that filters commands as you type, making it easy to find and execute actions like "Open File," "Save," or "Change Theme" with just a few keystrokes. This is a core tenet of the "keyboard-first" philosophy.

The Theme System
The Theme System is a core part of the IDE's customizability, designed to be simple and lightweight.

Functionality: It allows users to define color schemes for the entire UI and for syntax highlighting using a simple, human-readable file format (.theme).

Design: Themes are simple text files. The IDE parses these files and applies the specified R,G,B color values to the UI elements. This keeps the theming engine from becoming a complex, resource-heavy system.

The Plugin System
The Plugin System is how WOFL IDE's core functionality remains minimal while still being extensible.

Design: The system is intentionally simple, designed to add new features or language support without bloating the main executable.

How it works: It provides a standardized way to load modular pieces of code at runtime, allowing community members or yourself to add new features like advanced Git integration, more file utilities, or new syntax highlighting languages.

C