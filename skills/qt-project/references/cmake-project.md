# CMake Project Reference (Qt5)

## Key differences from Qt6 CMake

| Qt6 | Qt5 |
|-----|-----|
| `find_package(Qt6 ...)` | `find_package(Qt5 ...)` |
| `qt_add_executable(name ...)` | `add_executable(name ...)` |
| `qt_standard_project_setup()` | Manual `set(CMAKE_AUTOMOC ON)` etc. |
| `qt_add_qml_module(...)` | `.qrc` + `qt5_add_resources()` |
| `qt_` (versionless) cmds | `qt5_`-prefixed cmds |

## Basic Qt5 Widgets App (CMake)

```cmake
cmake_minimum_required(VERSION 3.14)
project(MyApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Qt5 requires manual AUTOMOC/AUTOUIC/AUTORCC
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt5 REQUIRED COMPONENTS Widgets)

add_executable(myapp
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
    resources.qrc
)

target_link_libraries(myapp PRIVATE Qt5::Widgets)
```

## Qt5 Quick/QML App (CMake)

```cmake
cmake_minimum_required(VERSION 3.14)
project(MyQmlApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt5 REQUIRED COMPONENTS Quick Qml)

qt5_add_resources(myapp_qml qml.qrc)

add_executable(myqmlapp
    main.cpp
    ${myapp_qml}
)

target_link_libraries(myqmlapp PRIVATE Qt5::Quick Qt5::Qml)

# For QML singleton types in CMake (Qt 5.15+):
set_source_files_properties(MySingleton.qml PROPERTIES
    QT_QML_SINGLETON_TYPE TRUE
)
```

## Qt5 Library (CMake)

```cmake
cmake_minimum_required(VERSION 3.14)
project(mylib LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt5 REQUIRED COMPONENTS Core Gui)

add_library(mylib SHARED
    mylib.cpp
    mylib.h
)

target_link_libraries(mylib PUBLIC Qt5::Core Qt5::Gui)
target_include_directories(mylib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
```

## Qt5 CMake commands reference

| Command | Purpose | Available since |
|---------|---------|-----------------|
| `qt5_wrap_ui(out_var file.ui ...)` | Generate UI headers | Qt 5.0 |
| `qt5_wrap_cpp(out_var file.h ...)` | Generate MOC sources | Qt 5.0 |
| `qt5_add_resources(out_var file.qrc ...)` | Compile Qt resources | Qt 5.0 |
| `qt5_add_big_resources(out_var file.qrc ...)` | Compile large resources | Qt 5.0 |
| `qt5_generate_moc(file.h out_var)` | Generate MOC for header | Qt 5.0 |
| `qt5_add_dbus_interface(out_var xml ...)` | Generate DBus interface | Qt 5.0 |
| `qt5_add_dbus_adaptor(out_var xml ...)` | Generate DBus adaptor | Qt 5.0 |
| `qt5_use_modules(target module ...)` | Legacy module linking | Qt 5.0 (deprecated) |

## Finding Qt5 in CMake

```cmake
# Common patterns for detecting Qt5:
find_package(Qt5 QUIET COMPONENTS Widgets)
if(NOT Qt5_FOUND)
    message(FATAL_ERROR "Qt5 not found. Install Qt5 or set CMAKE_PREFIX_PATH")
endif()

# Common Qt5 install paths:
# macOS:   /usr/local/opt/qt5/  or  ~/Qt/5.15.2/clang_64/
# Linux:   /usr/lib/x86_64-linux-gnu/cmake/Qt5/
# Windows: C:/Qt/5.15.2/msvc2019_64/
# Generic: export CMAKE_PREFIX_PATH=/path/to/Qt/5.15.2/gcc_64
```
