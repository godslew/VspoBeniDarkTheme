# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

VspoBeniDarkTheme is a custom dark theme plugin for JetBrains IDEs (IntelliJ IDEA 2025.1+). It provides a purple-teal color scheme inspired by Vspo Beni.

## Build and Development

This is a resource-only plugin with no Java/Kotlin code. Development workflow:

- **Build**: Use IntelliJ IDEA's "Build > Prepare Plugin Module for Deployment" to create a deployable zip
- **Test**: Run a sandboxed IDE instance via "Run > Run Plugin" in IntelliJ
- **Install locally**: Copy the built zip to the IDE's plugins directory or install via Settings > Plugins > Install from disk

## Architecture

### Theme Components

1. **plugin.xml** (`resources/META-INF/plugin.xml`) - Plugin manifest defining metadata and theme provider registration
2. **VspoBeniDarkTheme.theme.json** (`resources/theme/`) - UI component colors and styling (buttons, menus, tool windows, etc.)
3. **vspo_beni_theme.xml** (`resources/theme/`) - Editor color scheme (syntax highlighting, gutter, console colors)

### Color Palette

The theme uses a consistent color system defined in the JSON file's `colors` section:
- **Primary**: Purple tones (#6842AB, #4E3280, #8B6BC4)
- **Secondary**: Teal/green (#68B39E, #4A9180, #8FCAB8)
- **Accent**: Pink (#EBB4FE, #D499EB)
- **Background**: Dark purple (#1C1828, #1A1625, #2A2635)

All UI components reference these semantic color names rather than hardcoded hex values.

### IDE Compatibility

- Minimum IDE version: 2025.1 (build 251+)
- Platform dependency: `com.intellij.modules.platform`