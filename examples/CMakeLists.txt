# This file is part of the KD Soap project.
#
# SPDX-FileCopyrightText: 2012 Klarälvdalens Datakonsult AB, a KDAB Group company <info@kdab.com>
#
# SPDX-License-Identifier: MIT
#

find_package(
    Qt${QT_VERSION_MAJOR} ${QT_MIN_VERSION}
    COMPONENTS Widgets CONFIG
    REQUIRED
)
list(APPEND QT_LIBRARIES Qt${QT_VERSION_MAJOR}::Widgets)

include(${CMAKE_BINARY_DIR}/KDSoap/KDSoapMacros.cmake)

# Each example builds a target named after its directory.
# The repository's compile settings are applied here, to keep them out of the examples' own CMakeLists.txt.
foreach(example helloworld_client helloworld_server bank_gui bank_wsdl)
    add_subdirectory(${example})
    kdsoap_apply_compile_settings(${example})
endforeach()
