# Contributing to Qt5 AI Skills

This is an adaptation of the [Qt Company's agent-skills](https://github.com/TheQtCompanyRnD/agent-skills)
project for Qt5. Please refer to the original project's CONTRIBUTING.md for the full
contribution guidelines.

## Key adaptation principles

1. **Qt5 first, not Qt6.** Any rule, pattern, or example must work with Qt5.12–5.15.
2. **Default to qmake.** Qt5's primary build system is qmake. CMake is a secondary option.
3. **Versioned QML imports.** Qt5 requires version numbers on all QML imports.
4. **No Qt6-only features.** Avoid `qt_standard_project_setup()`, `qt_add_qml_module()`,
   `MultiEffect`, `reuseItems`, `pragma ComponentBehavior`, and other Qt6 additions.
5. **Preserve back-compat.** When a Qt6 feature has a Qt5 equivalent, document both.
