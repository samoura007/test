cmake_minimum_required(VERSION 3.16)

project(QtGraphicsGame VERSION 1.0 LANGUAGES CXX)

# Qt projects require C++17 or newer
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Enable automatic handling of Qt's Meta-Object Compiler (moc)
# and User Interface Compiler (uic)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

# Find the required Qt components
# This works for both Qt5 and Qt6
find_package(Qt6 REQUIRED COMPONENTS Widgets Gui)
if(NOT Qt6_FOUND)
    find_package(Qt5 REQUIRED COMPONENTS Widgets Gui)
endif()

# Define the source files
set(SOURCES
    main.cpp
    player.cpp
    player.hpp
)

# Create the executable
add_executable(QtGraphicsGame ${SOURCES})

# Link the necessary Qt libraries
target_link_libraries(QtGraphicsGame PRIVATE 
    Qt::Widgets
    Qt::Gui
)

# Optional: Set the output directory for the executable
set_target_properties(QtGraphicsGame PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)
