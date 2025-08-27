Configuration
WOFL IDE is designed to be highly customizable. While it's built to be fast and minimal out of the box, you can easily tweak its behavior and appearance to suit your personal preferences. All configuration settings are stored in a single, simple text file.

Location
The main configuration file is named config.ini and is located in the application's roaming data directory. This ensures your settings persist across different versions of the IDE and are not tied to the main executable.

Windows: %APPDATA%\WoflIDE\config.ini

Linux: ~/.config/wofl-ide/config.ini

File Format
The config.ini file uses a simple key=value format, similar to a standard INI file. You can open and edit this file with any text editor.

Settings Reference
Here is a list of common configuration settings you can modify. You only need to include the settings you want to change in your config.ini file.

[General]
This section controls the general behavior and appearance of the IDE.

theme: The name of the theme to apply on startup.

Example: theme=Dark

You can find available themes in the themes/ subdirectory of your configuration folder.

font_name: The font to be used for the editor.

Example: font_name=Consolas

font_size: The font size in pixels.

Example: font_size=14

tab_width: The number of spaces a tab character represents.

Example: tab_width=4

show_line_numbers: Controls whether line numbers are displayed on the left side of the editor.

Example: show_line_numbers=true

word_wrap: Enables or disables word wrapping.

Example: word_wrap=false

