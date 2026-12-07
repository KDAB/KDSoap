# This file is part of the KD Soap project.
#
# SPDX-FileCopyrightText: 2014 Klarälvdalens Datakonsult AB, a KDAB Group company <info@kdab.com>
#
# SPDX-License-Identifier: MIT
#

set(optionaltype_boost_optional_SRCS test_boostapi.cpp)
set(KSWSDL2CPP_OPTION -optional-element-type boost-optional)
set(WSDL_FILES test.wsdl)
add_unittest(${optionaltype_boost_optional_SRCS})
target_include_directories(
    test_boostapi
    PRIVATE ${BOOST_OPTIONAL_DIR}
)
