#######################################################################
#  COPYRIGHT (C) 2026 SAMUEL ZORMEISTER, ALL RIGHTS RESERVED.
#
#  Redistribution and use in source and binary forms, with or without modification, 
#  are permitted provided that the following conditions are met:
#
#  1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
#
#  2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and 
#     the following disclaimer in the documentation and/or other materials provided with the distribution.
#
#  3. Neither the name of the copyright holder nor the names of its contributors may be used to 
#     endorse or promote products derived from this software without specific prior written permission.
#
#  THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS” AND ANY EXPRESS OR IMPLIED WARRANTIES,
#  INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
#  IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
#  (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
#  HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
#  ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
#######################################################################

cmake_minimum_required(VERSION 3.25)
project(compressonator C CXX)

#### Arguably the most botched CMake file I've written, ever.

set(COMPRESSONATOR_SRCROOT ${CMAKE_CURRENT_LIST_DIR}/Source)

file(GLOB_RECURSE 
     COMPRESSONATOR_SOURCES 
     CONFIGURE_DEPENDS "${COMPRESSONATOR_SRCROOT}/*.cpp" 
                       "${COMPRESSONATOR_SRCROOT}/*.c" 
                       "${COMPRESSONATOR_SRCROOT}/*.cxx"
)

file(GLOB_RECURSE 
     ASM_SOURCES 
     CONFIGURE_DEPENDS 
     "${COMPRESSONATOR_SRCROOT}/*.asm"
)

add_library(Compressonator STATIC
    ${COMPRESSONATOR_SOURCES}

    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/ASTC/ARM/stb_image.c
)

target_link_libraries(Compressonator PRIVATE Half)

target_include_directories(Compressonator PUBLIC ${CMAKE_CURRENT_LIST_DIR}/Header)

if (CMAKE_CXX_COMPILER_ID STREQUAL Clang OR CMAKE_CXX_COMPILER_ID STREQUAL AppleClang)
    target_compile_options(Compressonator PRIVATE
        -Wno-c++11-narrowing
        -Wno-nonportable-include-path
    )
elseif (CMAKE_CXX_COMPILER_ID STREQUAL GNU)
    target_compile_options(Compressonator PRIVATE
        -Wno-narrowing
    )
else()
    if (CMAKE_SYSTEM_NAME STREQUAL Windows)
        enable_language(ASM_MASM)

        if (CMAKE_SIZEOF_VOID_P EQUAL 8)
            target_compile_definitions(Compressonator PRIVATE
                X64=1
                USE_SSE2=1
            )

            set_source_files_properties(${ASM_SOURCES}
                                        PROPERTIES 
                                        COMPILE_FLAGS "/Cp /Zi")

            target_sources(Compressonator PRIVATE ${ASM_SOURCES})
        else()
            target_compile_definitions(Compressonator PRIVATE
                X64=0
            )

            set_source_files_properties(${ASM_SOURCES}
                                        PROPERTIES 
                                        COMPILE_FLAGS "/Cp /Zi")

            target_sources(Compressonator PRIVATE ${ASM_SOURCES})
        endif()
    endif()
endif()

target_include_directories(Compressonator PRIVATE 
    ${CMAKE_CURRENT_LIST_DIR}/Header/Internal
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/ASTC
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/ASTC/ARM
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/ATC
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/ATI
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/BC6H
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/BC7
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/Block
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/Buffer
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/DXT
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/DXTC
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/ETC
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/ETC/etcpack
    ${CMAKE_CURRENT_LIST_DIR}/Header/Codec/GT
)

if(LINUX)
target_compile_options(Compressonator PRIVATE -fPIC)
endif()
