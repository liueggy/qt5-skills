# qmake Project Reference (Qt5)

## Basic Qt5 Widgets App (.pro)

```qmake
TEMPLATE = app
TARGET = MyApp
QT += core gui widgets

CONFIG += c++17
CONFIG += debug_and_release

SOURCES += \
    main.cpp \
    mainwindow.cpp \
    mywidget.cpp

HEADERS += \
    mainwindow.h \
    mywidget.h

FORMS += \
    mainwindow.ui

RESOURCES += \
    resources.qrc
```

## Qt5 Quick/QML App (.pro)

```qmake
TEMPLATE = app
TARGET = MyQmlApp
QT += core gui quick qml

CONFIG += c++17
CONFIG += qtquickcompiler  # Qt 5.11+

SOURCES += \
    main.cpp

RESOURCES += \
    qml.qrc

# QML import paths
QML_IMPORT_PATH = $$PWD/qml

# Android deployment
android: {
    QT += androidextras
}
```

## Qt5 Library (.pro)

```qmake
TEMPLATE = lib
TARGET = mylib
QT += core gui

CONFIG += c++17
CONFIG += shared dll

SOURCES += \
    mylib.cpp

HEADERS += \
    mylib.h

DESTDIR = $$PWD/bin
```

## Platform conditionals

```qmake
win32 {
    LIBS += -lws2_32
}
unix:!macx {
    LIBS += -lrt
}
macx {
    QMAKE_MACOSX_DEPLOYMENT_TARGET = 10.15
}
```

## Common qmake variables

| Variable | Purpose |
|----------|---------|
| `TEMPLATE` | app, lib, subdirs |
| `TARGET` | Output binary name |
| `QT` | Qt modules to link |
| `CONFIG` | Build configuration flags |
| `DEFINES` | Preprocessor defines |
| `INCLUDEPATH` | Include directories |
| `LIBS` | Libraries to link |
| `DESTDIR` | Output directory |
| `MOC_DIR` | MOC output directory |
| `OBJECTS_DIR` | Object files directory |
| `RCC_DIR` | Resource compiler output |
| `UI_DIR` | UIC output directory |
| `QML_IMPORT_PATH` | QML import search paths |
| `QML_DESIGNER_IMPORT_PATH` | QML designer import paths |

## Common CONFIG flags

| Flag | Purpose |
|------|---------|
| `c++17` / `c++14` / `c++11` | C++ standard |
| `debug` / `release` | Build type |
| `debug_and_release` | Both build types |
| `qtquickcompiler` | QML ahead-of-time compilation (5.11+) |
| `shared` / `static` | Library type |
| `plugin` | Qt plugin |
| `warn_on` / `warn_off` | Warning level |
| `exceptions` | Enable C++ exceptions |
| `rtti` | Enable RTTI |
