WOFL IDE's theming system is a powerful way to personalize your coding environment. It's designed to be lightweight and simple, allowing you to create and share your own color schemes easily.

The Theme System
The theme system in WOFL IDE gives you full control over the colors of your editor and its syntax highlighting. Themes are stored as simple text files that can be edited and shared with other users.

Theme File Location
All theme files have a .theme extension and are stored in a dedicated directory.

Windows: %APPDATA%\WoflIDE\themes\

Linux: ~/.config/wofl-ide/themes/ (This is a common convention, though not explicitly stated in the provided documents.)

To apply a theme, you can either select it from the Themes menu or use the Command Palette (Ctrl+P).

Theme File Format
Each .theme file is a simple text document that uses a key=value format. Colors are defined using the R,G,B format, with values ranging from 0-255.

Here is an example of the file format:

Ini, TOML

name=My Theme
author=Your Name

# Core editor colors
bg=30,30,30
fg=220,220,220
selection_bg=50,80,120
selection_fg=255,255,255

# Syntax highlighting
syntax_keyword=86,156,214
syntax_string=206,145,120
syntax_comment=106,153,85
syntax_number=181,206,168

# UI elements
line_bg=25,25,25
line_num_bg=20,20,20
line_num_fg=120,120,120
status_bg=30,30,30
status_fg=200,200,200
output_bg=25,25,25
output_fg=200,200,200
overlay_bg=40,40,40
overlay_fg=200,200,200
overlay_border=60,60,60
caret=200,200,200

# Font settings
font_name=Consolas
font_size=14
font_weight=400
Not all fields are mandatory, but this provides a comprehensive list of what can be customized.

Example Themes
Several themes are already available. Here are a couple of examples of the color palettes.

Claude (Dark Mode)
Crafted for readability and aesthetic appeal.

Background: RGB(31, 31, 31)

Text (Default): RGB(212, 212, 212)

Keywords: RGB(197, 134, 192) (Soft purple)

Strings: RGB(206, 145, 120) (Warm peach)

Comments: RGB(106, 153, 85) (Muted green)

Numbers: RGB(181, 206, 168) (Mint green)

Functions: RGB(220, 220, 170) (Pale yellow)

Identifiers: RGB(156, 220, 254) (Sky blue)

Selection Background: RGB(64, 78, 237) (Vibrant blue)

Caret: RGB(255, 255, 255)

Grok (Dark Mode)
A high-intensity coding aesthetic.

Background: RGB(20, 20, 20) (Deep black)

Text (Default): RGB(200, 200, 200) (Soft gray)

Keywords: RGB(0, 255, 123) (Vibrant green)

Strings: RGB(255, 165, 0) (Warm orange)

Comments: RGB(100, 100, 100) (Muted gray)

Numbers: RGB(255, 215, 0) (Bright gold)

Functions: RGB(0, 191, 255) (Cool cyan)

Identifiers: RGB(144, 238, 144) (Light green)

Selection Background: RGB(50, 50, 50) (Darker gray)

Caret: RGB(200, 200, 200)

These examples provide a great starting point for creating new themes or customizing existing ones.