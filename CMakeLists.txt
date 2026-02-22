cmake_minimum_required(VERSION 3.21)

project(FireShip LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_PREFIX_PATH "C:/Qt/6.10.2/msvc2022_64")
find_package(Qt6 REQUIRED COMPONENTS Core Gui Qml Quick)

qt_standard_project_setup()
qt6_add_resources(ADD_RESOURCES "assets/assets.qrc")

qt_add_executable(FireShip
    main.cpp
    ${ADD_RESOURCES}
)

qt_add_qml_module(FireShip
    URI FireShip
    VERSION 1.0
    QML_FILES main.qml
    SOURCES Controller.h Controller.cpp
    QML_FILES Bullet.qml
    SOURCES Bullet.h Bullet.cpp
    SOURCES Enemy.h Enemy.cpp
    QML_FILES Enemy.qml
    RESOURCES assets/assets.qrc
)

# Qt for iOS sets MACOSX_BUNDLE_GUI_IDENTIFIER automatically since Qt 6.1.
# If you are developing for iOS or macOS you should consider setting an
# explicit, fixed bundle identifier manually though.
set_target_properties(FireShip PROPERTIES
    # MACOSX_BUNDLE_GUI_IDENTIFIER com.example.FireShip
    # MACOSX_BUNDLE_BUNDLE_VERSION ${PROJECT_VERSION}
    # MACOSX_BUNDLE_SHORT_VERSION_STRING ${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
    # MACOSX_BUNDLE TRUE
    # WIN32_EXECUTABLE TRUE
    AUTOMOC ON
)

target_link_libraries(FireShip
    PRIVATE Qt6::Quick
    )

include(GNUInstallDirs)
install(TARGETS FireShip
    BUNDLE DESTINATION .
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR})
