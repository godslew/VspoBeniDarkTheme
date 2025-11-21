# VspoBeniDarkTheme

A custom dark theme plugin for JetBrains IDEs featuring a purple-teal color scheme inspired by Vspo Beni.

## Features

- **Modern Dark Theme**: Carefully crafted purple-teal color palette with excellent contrast
- **Complete Coverage**: Themed UI components including editors, tool windows, menus, and dialogs
- **Syntax Highlighting**: Custom editor color scheme optimized for readability
- **JetBrains Compatible**: Works with IntelliJ IDEA, PyCharm, WebStorm, and other JetBrains IDEs

## Preview

![VspoBeniDarkTheme Screenshot](screenshots/sample.png)

## Color Palette

### Primary Colors
- ![#6842AB](https://img.shields.io/badge/-6842AB-6842AB?style=flat-square) **Main**: `#6842AB` - Rich purple for primary UI elements
- ![#4E3280](https://img.shields.io/badge/-4E3280-4E3280?style=flat-square) **Dark**: `#4E3280` - Darker purple for pressed states
- ![#8B6BC4](https://img.shields.io/badge/-8B6BC4-8B6BC4?style=flat-square) **Light**: `#8B6BC4` - Lighter purple for hover states

### Secondary Colors
- ![#68B39E](https://img.shields.io/badge/-68B39E-68B39E?style=flat-square) **Main**: `#68B39E` - Teal/green for highlights and interactive elements
- ![#4A9180](https://img.shields.io/badge/-4A9180-4A9180?style=flat-square) **Dark**: `#4A9180` - Darker teal for search and completion
- ![#8FCAB8](https://img.shields.io/badge/-8FCAB8-8FCAB8?style=flat-square) **Light**: `#8FCAB8` - Lighter teal for links and accents

### Accent Colors
- ![#EBB4FE](https://img.shields.io/badge/-EBB4FE-EBB4FE?style=flat-square) **Main**: `#EBB4FE` - Soft pink for special emphasis and keywords
- ![#D499EB](https://img.shields.io/badge/-D499EB-D499EB?style=flat-square) **Dark**: `#D499EB` - Deeper pink for visited links

### Background Colors
- ![#1C1828](https://img.shields.io/badge/-1C1828-1C1828?style=flat-square) **Main**: `#1C1828` - Deep purple base background
- ![#1A1625](https://img.shields.io/badge/-1A1625-1A1625?style=flat-square) **Dark**: `#1A1625` - Darker purple for secondary panels
- ![#2A2635](https://img.shields.io/badge/-2A2635-2A2635?style=flat-square) **Light**: `#2A2635` - Lighter purple for elevated surfaces

### Additional Colors
- ![#E8E6ED](https://img.shields.io/badge/-E8E6ED-E8E6ED?style=flat-square) **Foreground**: `#E8E6ED` - Primary text color
- ![#FF5449](https://img.shields.io/badge/-FF5449-FF5449?style=flat-square) **Error**: `#FF5449` - Error states and messages
- ![#F0A732](https://img.shields.io/badge/-F0A732-F0A732?style=flat-square) **Warning**: `#F0A732` - Warning indicators
- ![#3D3A47](https://img.shields.io/badge/-3D3A47-3D3A47?style=flat-square) **Border**: `#3D3A47` - UI borders and separators

## Requirements

- JetBrains IDE version 2025.1 or later (build 251+)
- Compatible with IntelliJ IDEA, PyCharm, WebStorm, and other IntelliJ Platform-based IDEs

## Installation

### From Disk

1. Download the latest release ZIP file
2. Open your JetBrains IDE
3. Go to **Settings/Preferences** > **Plugins**
4. Click the gear icon ⚙️ and select **Install Plugin from Disk...**
5. Select the downloaded ZIP file
6. Restart the IDE

### From Marketplace (Coming Soon)

The plugin will be available on the JetBrains Marketplace.

## Activation

1. Go to **Settings/Preferences** > **Appearance & Behavior** > **Appearance**
2. Select **VspoBeniDarkTheme** from the Theme dropdown
3. Click **Apply** and **OK**

## Development

### Building from Source

1. Clone this repository
2. Open the project in IntelliJ IDEA
3. Use **Build** > **Prepare Plugin Module for Deployment** to create a ZIP file

### Testing

Run a sandboxed IDE instance:
- **Run** > **Run Plugin** in IntelliJ IDEA

### Project Structure

```
VspoBeniDarkTheme/
├── resources/
│   ├── META-INF/
│   │   └── plugin.xml           # Plugin manifest
│   └── theme/
│       ├── VspoBeniDarkTheme.theme.json  # UI theme definition
│       └── vspo_beni_theme.xml           # Editor color scheme
└── README.md
```

## Contributing

Contributions are welcome! Feel free to:
- Report issues or bugs
- Suggest color palette improvements
- Submit pull requests with enhancements

## License

[Specify your license here - e.g., MIT, Apache 2.0, etc.]

## Acknowledgments

Inspired by Vspo Beni's aesthetic and color scheme.

---

**Note**: This is a community-created theme and is not officially affiliated with Vspo or related entities.