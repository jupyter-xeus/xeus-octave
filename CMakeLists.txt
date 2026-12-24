# ##################################################################################################
# Copyright (c) 2022, Giulio Girardi
#
# Distributed under the terms of the GNU General Public License v3.
#
# The full license is in the file LICENSE, distributed with this software.
# ##################################################################################################

cmake_minimum_required(VERSION 3.24)
project(xeus-octave)

set(XEUS_OCTAVE_INCLUDE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/include)

# Versioning
# ==========

file(
    STRINGS "${XEUS_OCTAVE_INCLUDE_DIR}/xeus-octave/config.hpp" version_defines
    REGEX "#define XEUS_OCTAVE_VERSION_(MAJOR|MINOR|PATCH)"
)
foreach(ver ${version_defines})
    if(ver MATCHES "#define XEUS_OCTAVE_VERSION_(MAJOR|MINOR|PATCH) +([^ ]+)$")
        set(
            XEUS_OCTAVE_VERSION_${CMAKE_MATCH_1}
            "${CMAKE_MATCH_2}"
            CACHE INTERNAL ""
        )
    endif()
endforeach()
set(
    ${PROJECT_NAME}_VERSION
    ${XEUS_OCTAVE_VERSION_MAJOR}.${XEUS_OCTAVE_VERSION_MINOR}.${XEUS_OCTAVE_VERSION_PATCH}
)
message(STATUS "Building xeus-octave v${${PROJECT_NAME}_VERSION}")

# Build options
# =============

option(XEUS_OCTAVE_DISABLE_ARCH_NATIVE "disable -march=native flag" OFF)
option(XEUS_OCTAVE_DISABLE_TUNE_GENERIC "disable -mtune=generic flag" OFF)

option(XEUS_OCTAVE_BUILD_STATIC "Build xeus-octave static library" OFF)
option(XEUS_OCTAVE_BUILD_SHARED "Split xoctave build into executable and library" ON)
option(XEUS_OCTAVE_BUILD_EXECUTABLE "Build the xoctave executable" ON)

option(XEUS_OCTAVE_PKG_REBUILD "Run pkg rebuild upon starting the kernel" OFF)

option(
    XEUS_OCTAVE_USE_SHARED_XEUS_ZMQ
    "Link xeus-octave with the xeus-zmq shared library (instead of the static library)"
    ON
)
option(
    XEUS_OCTAVE_USE_SHARED_XEUS_OCTAVE
    "Link xoctave with the xeus-octave shared library (instead of the static library)"
    ON
)

if(EMSCRIPTEN)
    set_property(GLOBAL PROPERTY TARGET_SUPPORTS_SHARED_LIBS TRUE)
    set(XEUS_OCTAVE_BUILD_STATIC ON)
    set(XEUS_OCTAVE_BUILD_SHARED OFF)
    set(XEUS_OCTAVE_BUILD_EXECUTABLE ON)
    set(XEUS_OCTAVE_USE_SHARED_XEUS_OCTAVE OFF)
    set(XEUS_OCTAVE_DISABLE_ARCH_NATIVE ON)
    set(XEUS_OCTAVE_DISABLE_TUNE_GENERIC ON)
endif()

# Dependencies
# ============

find_package(PNG REQUIRED)

if(NOT EMSCRIPTEN)
    set(xeus_zmq_REQUIRED_VERSION 3.0.0)
    find_package(xeus-zmq ${xeus_zmq_REQUIRED_VERSION} REQUIRED)
    find_package(glad REQUIRED)
    find_package(glfw3)
else()
    find_package(xeus-lite REQUIRED)
endif()

find_package(PkgConfig REQUIRED)
pkg_check_modules(octinterp REQUIRED IMPORTED_TARGET GLOBAL octinterp>=10.0)

# Workaround for an Octave 11.3.0 packaging bug: liboctinterp is built with HAVE_GLBLENDFUNCSEPARATE
# (which adds a virtual method to octave::opengl_functions, shifting its vtable), but the installed
# octave-config.h does not export the macro. Downstream code compiled without it gets a mismatched
# vtable layout and virtual calls such as opengl_functions::glViewport crash. Detect the mismatch
# and compensate.
if(octinterp_VERSION VERSION_GREATER_EQUAL 11.0)
    file(
        GLOB OCTAVE_CONFIG_H
        LIST_DIRECTORIES false
        "${octinterp_INCLUDE_DIRS}/octave-config.h"
        "${octinterp_INCLUDE_DIRS}/octave/octave-config.h"
    )
    set(OCTAVE_CONFIG_DEFINES_GLBLEND OFF)
    foreach(_h ${OCTAVE_CONFIG_H})
        file(READ "${_h}" _c)
        if(_c MATCHES "define[ \t]+HAVE_GLBLENDFUNCSEPARATE")
            set(OCTAVE_CONFIG_DEFINES_GLBLEND ON)
        endif()
    endforeach()
    if(NOT OCTAVE_CONFIG_DEFINES_GLBLEND)
        find_library(
            OCTINTERP_SHARED_LIB
            NAMES octinterp
            PATHS ${octinterp_LIBRARY_DIRS} ${octinterp_LIBDIR}
            PATH_SUFFIXES "octave/${octinterp_VERSION}" "octave"
        )
        if(OCTINTERP_SHARED_LIB AND CMAKE_NM)
            execute_process(
                COMMAND ${CMAKE_NM} -D "${OCTINTERP_SHARED_LIB}"
                OUTPUT_VARIABLE _nm_out
                ERROR_QUIET
            )
            if(_nm_out MATCHES "U glBlendFuncSeparate")
                message(
                    STATUS
                        "Octave ${octinterp_VERSION}: liboctinterp built with "
                        "HAVE_GLBLENDFUNCSEPARATE but octave-config.h does not "
                        "export it; defining it for xeus-octave (ABI workaround)"
                )
                add_compile_definitions(HAVE_GLBLENDFUNCSEPARATE=1)
            endif()
        endif()
    endif()
endif()

# Configuration
# =============

include(GNUInstallDirs)

if(NOT DEFINED XEUS_OCTAVE_KERNELSPEC_PATH)
    set(XEUS_OCTAVE_KERNELSPEC_PATH "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_BINDIR}/")
endif()

if(EMSCRIPTEN)
    # Requires version variable, octinterp_VERSION, set by Octave dependency
    configure_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/share/jupyter/kernels/xoctave/kernel_wasm.json.in"
        "${CMAKE_CURRENT_SOURCE_DIR}/share/jupyter/kernels/xoctave/kernel.json"
    )
    configure_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/wasm/env_vars.js.in"
        "${CMAKE_CURRENT_SOURCE_DIR}/wasm/env_vars.js"
    )
else()
    configure_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/share/jupyter/kernels/xoctave/kernel.json.in"
        "${CMAKE_CURRENT_SOURCE_DIR}/share/jupyter/kernels/xoctave/kernel.json"
    )
endif()

# Compiler flags
# ==============

include(CheckCXXCompilerFlag)

if(
    CMAKE_CXX_COMPILER_ID MATCHES "Clang"
    OR CMAKE_CXX_COMPILER_ID MATCHES "GNU"
    OR CMAKE_CXX_COMPILER_ID MATCHES "Intel"
)
    if(XEUS_OCTAVE_DISABLE_ARCH_NATIVE AND NOT XEUS_OCTAVE_DISABLE_TUNE_GENERIC)
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -mtune=generic")
    elseif(XEUS_OCTAVE_DISABLE_TUNE_GENERIC)
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS}")
    else()
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -march=native")
    endif()
endif()

# Source files
# ============

set(
    XEUS_OCTAVE_HEADERS
    include/xeus-octave/config.hpp
    include/xeus-octave/display.hpp
    include/xeus-octave/input.hpp
    include/xeus-octave/output.hpp
    include/xeus-octave/plotstream.hpp
    include/xeus-octave/tex2html.hpp
    include/xeus-octave/tk_plotly.hpp
    include/xeus-octave/utils.hpp
    include/xeus-octave/xinterpreter.hpp
)

if(NOT EMSCRIPTEN)
    list(
        APPEND
        XEUS_OCTAVE_HEADERS
        include/xeus-octave/opengl.hpp
        include/xeus-octave/tk_notebook.hpp
    )
endif()

set(
    XEUS_OCTAVE_SRC
    src/display.cpp src/input.cpp src/output.cpp src/tk_plotly.cpp src/xinterpreter.cpp
)

if(NOT EMSCRIPTEN)
    list(APPEND XEUS_OCTAVE_SRC src/tk_notebook.cpp)
endif()

set(XEUS_OCTAVE_MAIN_SRC src/main.cpp)
set(XEUS_OCTAVE_MAIN_WASM_SRC src/main_wasm.cpp)

# Targets and link - Macros
# =========================

include(CheckCXXCompilerFlag)
include(cmake/CompilerWarnings.cmake)

set(
    CMAKE_INSTALL_RPATH
    "${CMAKE_INSTALL_PREFIX}/lib; ${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}"
)

macro(xeus_octave_set_common_options target_name)
    xeus_octave_target_add_compile_warnings(${target_name})

    target_compile_features(${target_name} PRIVATE cxx_std_17)
    if(
        CMAKE_CXX_COMPILER_ID MATCHES "Clang"
        OR CMAKE_CXX_COMPILER_ID MATCHES "GNU"
        OR CMAKE_CXX_COMPILER_ID MATCHES "Intel"
    )
        # Mtune generic/native
        if(XEUS_OCTAVE_DISABLE_ARCH_NATIVE AND NOT XEUS_OCTAVE_DISABLE_TUNE_GENERIC)
            target_compile_options(${target_name} PUBLIC -mtune=generic)
        elseif(XEUS_OCTAVE_DISABLE_TUNE_GENERIC)

        else()
            target_compile_options(${target_name} PUBLIC -march=native)
        endif()

    endif()

    if(APPLE)
        set_target_properties(${target_name} PROPERTIES MACOSX_RPATH ON)
    else()
        set_target_properties(
            ${target_name} PROPERTIES BUILD_WITH_INSTALL_RPATH 1 SKIP_BUILD_RPATH FALSE
        )
    endif()

    set_target_properties(${target_name} PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
endmacro()

# Common macro kernels (xoctave)
macro(xeus_octave_set_kernel_options target_name)
    if(XEUS_OCTAVE_USE_SHARED_XEUS_OCTAVE)
        target_link_libraries(${target_name} PRIVATE xeus-octave)
        if(CMAKE_DL_LIBS)
            target_link_libraries(${target_name} PRIVATE ${CMAKE_DL_LIBS} util)
        endif()
    else()
        target_link_libraries(${target_name} PRIVATE xeus-octave-static)
    endif()

    if(NOT EMSCRIPTEN)
        find_package(Threads)
        target_link_libraries(${target_name} PRIVATE ${CMAKE_THREAD_LIBS_INIT})
    endif()

endmacro()

# Scripts directory for xeus-octave
set(
    XEUS_OCTAVE_SCRIPTS_BASEDIR
    "share"
    CACHE STRING "Xeus-octave scripts base directory"
)

# Common macro for shared and static library
macro(xeus_octave_create_target target_name linkage output_name)
    string(TOUPPER "${linkage}" linkage_upper)

    if(NOT ${linkage_upper} MATCHES "^(SHARED|STATIC)$")
        message(FATAL_ERROR "Invalid library linkage: ${linkage}")
    endif()

    add_library(${target_name} ${linkage_upper} ${XEUS_OCTAVE_SRC} ${XEUS_OCTAVE_HEADERS})
    xeus_octave_set_common_options(${target_name})

    set_target_properties(
        ${target_name}
        PROPERTIES
            PUBLIC_HEADER "${XEUS_OCTAVE_HEADERS}"
            PREFIX ""
            VERSION ${${PROJECT_NAME}_VERSION}
            SOVERSION ${XEUS_OCTAVE_VERSION_MAJOR}
            OUTPUT_NAME "lib${output_name}"
    )

    target_compile_definitions(
        ${target_name}
        PUBLIC "XEUS_OCTAVE_EXPORTS"
        PRIVATE XEUS_OCTAVE_OVERRIDE_PATH="${CMAKE_INSTALL_PREFIX}/share/xeus-octave"
    )

    if(XEUS_OCTAVE_PKG_REBUILD)
        target_compile_definitions(${target_name} PRIVATE "XEUS_OCTAVE_PKG_REBUILD")
    endif()

    target_include_directories(
        ${target_name}
        PUBLIC $<BUILD_INTERFACE:${XEUS_OCTAVE_INCLUDE_DIR}> $<INSTALL_INTERFACE:include>
    )

    target_link_libraries(${target_name} PRIVATE PNG::PNG)

    if(EMSCRIPTEN)
        include(WasmBuildOptions)
        xeus_wasm_compile_options(${target_name})
        target_link_libraries(
            ${target_name}
            PUBLIC xeus PkgConfig::octinterp
            PRIVATE flang_rt.runtime
        )
    else()
        target_link_libraries(
            ${target_name}
            PUBLIC PkgConfig::octinterp
            PRIVATE glad::glad glfw
        )

        if(XEUS_OCTAVE_USE_SHARED_XEUS_ZMQ)
            target_link_libraries(${target_name} PUBLIC xeus-zmq)
        else()
            target_link_libraries(${target_name} PUBLIC xeus-zmq-static)
        endif()

        find_package(Threads)
        target_link_libraries(${target_name} PRIVATE ${CMAKE_THREAD_LIBS_INIT})
    endif()

    if(APPLE)
        target_link_libraries(${target_name} PRIVATE "-undefined dynamic_lookup")
    endif()

endmacro()

# xeus-octave
# ===========

set(XEUS_OCTAVE_TARGETS "")

if(XEUS_OCTAVE_BUILD_SHARED)
    # Build libraries
    xeus_octave_create_target(xeus-octave SHARED xeus-octave)
    list(APPEND XEUS_OCTAVE_TARGETS xeus-octave)
endif()

if(XEUS_OCTAVE_BUILD_STATIC)
    # On Windows, a static library should use a different output name to avoid the conflict with the
    # import library of a shared one.
    if(CMAKE_HOST_WIN32)
        xeus_octave_create_target(xeus-octave-static STATIC xeus-octave-static)
    else()
        xeus_octave_create_target(xeus-octave-static STATIC xeus-octave)
    endif()
    list(APPEND XEUS_OCTAVE_TARGETS xeus-octave-static)
endif()

# xeus-octave
# =======
if(XEUS_OCTAVE_BUILD_EXECUTABLE)
    if(NOT EMSCRIPTEN)
        add_executable(xoctave ${XEUS_OCTAVE_MAIN_SRC})
        xeus_octave_set_common_options(xoctave)
        xeus_octave_set_kernel_options(xoctave)
    else()
        include(WasmBuildOptions)
        add_executable(xoctave ${XEUS_OCTAVE_MAIN_WASM_SRC})
        target_link_libraries(xoctave PRIVATE xeus-lite)
        xeus_octave_set_kernel_options(xoctave)
        # emscripten 6 defaults to an older C++ standard; xeus-lite 6 headers (embind) require C++17
        target_compile_features(xoctave PRIVATE cxx_std_17)

        xeus_wasm_compile_options(xoctave)
        xeus_wasm_link_options(xoctave "web,worker")
        target_compile_options(xoctave PRIVATE ${octinterp_CFLAGS})
        target_link_options(
            xoctave
            PUBLIC
            "SHELL: --pre-js ${CMAKE_CURRENT_SOURCE_DIR}/wasm/env_vars.js"
            PUBLIC
            "SHELL: --post-js ${CMAKE_CURRENT_SOURCE_DIR}/wasm/post.js"
            PRIVATE
            ${octinterp_LDFLAGS}
            PRIVATE
            "SHELL: -L${CMAKE_INSTALL_PREFIX}/lib -lfreetype -lflang_rt.runtime -ltiff -ljpeg -lbz2 -lxml2 -lz -Wl,--allow-multiple-definition"
        )
    endif()
endif()

# Installation
# ============

include(CMakePackageConfigHelpers)

set(
    XEUS_OCTAVE_CMAKECONFIG_INSTALL_DIR
    "${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}"
    CACHE STRING "install path for xeus-octaveConfig.cmake"
)

# Install xeus-octave and xeus-octave-static
if(XEUS_OCTAVE_BUILD_SHARED)
    install(
        TARGETS ${XEUS_OCTAVE_TARGETS}
        EXPORT ${PROJECT_NAME}-targets
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/xeus-octave
    )

    # Makes the project importable from the build directory
    export(
        EXPORT ${PROJECT_NAME}-targets
        FILE "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Targets.cmake"
    )
endif()

# Install xoctave
if(XEUS_OCTAVE_BUILD_EXECUTABLE)
    install(TARGETS xoctave RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

    # Configuration and data directories for jupyter and xeus-octave
    set(
        XJUPYTER_DATA_DIR
        "share/jupyter"
        CACHE STRING "Jupyter data directory"
    )

    # Install xoctave Jupyter kernelspec
    set(KERNELSPEC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/share/jupyter/kernels)
    install(
        DIRECTORY ${KERNELSPEC_DIR}
        DESTINATION ${XJUPYTER_DATA_DIR}
        PATTERN "*.in" EXCLUDE
    )

    # Install xoctave scripts
    set(XOCTAVE_SCRIPTS_DIR ${CMAKE_CURRENT_SOURCE_DIR}/share/xeus-octave)
    install(
        DIRECTORY ${XOCTAVE_SCRIPTS_DIR}
        DESTINATION ${XEUS_OCTAVE_SCRIPTS_BASEDIR}
        PATTERN "*.in" EXCLUDE
    )

    # Extra path for installing Jupyter kernelspec
    if(XEXTRA_JUPYTER_DATA_DIR)
        install(
            DIRECTORY ${KERNELSPEC_DIR}
            DESTINATION ${XEXTRA_JUPYTER_DATA_DIR}
            PATTERN "*.in" EXCLUDE
        )
    endif()
endif()

# Configure 'xeus-octaveConfig.cmake' for a build tree
set(XEUS_OCTAVE_CONFIG_CODE "####### Expanded from \@XEUS_OCTAVE_CONFIG_CODE\@ #######\n")
set(
    XEUS_OCTAVE_CONFIG_CODE
    "${XEUS_OCTAVE_CONFIG_CODE}set(CMAKE_MODULE_PATH \"${CMAKE_CURRENT_SOURCE_DIR}/cmake;\${CMAKE_MODULE_PATH}\")\n"
)
set(
    XEUS_OCTAVE_CONFIG_CODE
    "${XEUS_OCTAVE_CONFIG_CODE}##################################################"
)
configure_package_config_file(
    ${PROJECT_NAME}Config.cmake.in "${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}Config.cmake"
    INSTALL_DESTINATION ${PROJECT_BINARY_DIR}
)

# Configure 'xeus-octaveConfig.cmake.in' for an install tree
set(XEUS_OCTAVE_CONFIG_CODE "")
configure_package_config_file(
    ${PROJECT_NAME}Config.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/${PROJECT_NAME}Config.cmake"
    INSTALL_DESTINATION ${XEUS_OCTAVE_CMAKECONFIG_INSTALL_DIR}
)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake
    VERSION ${${PROJECT_NAME}_VERSION}
    COMPATIBILITY AnyNewerVersion
)
install(
    FILES ${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/${PROJECT_NAME}Config.cmake
          ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}ConfigVersion.cmake
    DESTINATION ${XEUS_OCTAVE_CMAKECONFIG_INSTALL_DIR}
)

if(XEUS_OCTAVE_BUILD_SHARED)
    install(
        EXPORT ${PROJECT_NAME}-targets
        FILE ${PROJECT_NAME}Targets.cmake
        DESTINATION ${XEUS_OCTAVE_CMAKECONFIG_INSTALL_DIR}
    )
endif()

if(EMSCRIPTEN)
    install(
        FILES "$<TARGET_FILE_DIR:xoctave>/xoctave.js" "$<TARGET_FILE_DIR:xoctave>/xoctave.wasm"
        DESTINATION ${CMAKE_INSTALL_BINDIR}
    )
endif()
