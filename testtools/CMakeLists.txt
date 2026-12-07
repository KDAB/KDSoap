# This file is part of the KD Soap project.
#
# SPDX-FileCopyrightText: 2012 Klarälvdalens Datakonsult AB, a KDAB Group company <info@kdab.com>
#
# SPDX-License-Identifier: MIT
#

find_package(
    Qt${QT_VERSION_MAJOR} ${QT_MIN_VERSION}
    COMPONENTS Xml CONFIG
    REQUIRED
)
list(APPEND QT_LIBRARIES Qt${QT_VERSION_MAJOR}::Xml)

set(testtools_srcs httpserver_p.cpp testtools.qrc)

add_library(
    testtools STATIC
    ${testtools_srcs}
)
target_link_libraries(
    testtools ${QT_LIBRARIES} kdsoap
)
kdsoap_apply_compile_settings(testtools)
target_include_directories(
    testtools
    PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}
)
if(Qt5_POSITION_INDEPENDENT_CODE)
    set_target_properties(testtools PROPERTIES POSITION_INDEPENDENT_CODE TRUE)
endif()
