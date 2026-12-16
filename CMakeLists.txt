# Copyright (c) 2026 Alexander Shprenger <alexander@shprenger.com>
# SPDX-License-Identifier: MIT

cmake_minimum_required(VERSION 3.21)
project(ashprenger-json VERSION 0.1.0 LANGUAGES CXX)

if (POLICY CMP0167)
    cmake_policy(SET CMP0167 NEW)
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

# The containers dependency: the git submodule in external/containers when present, otherwise FetchContent.
set(ASHPRENGER_CONTAINERS_DIR "${CMAKE_CURRENT_SOURCE_DIR}/external/containers"
        CACHE PATH "Path to the ashprenger-containers source tree")
set(ASHPRENGER_BUILD_TIMED OFF CACHE BOOL "The timed containers are not needed by JSON" FORCE)
if (EXISTS "${ASHPRENGER_CONTAINERS_DIR}/CMakeLists.txt")
    add_subdirectory("${ASHPRENGER_CONTAINERS_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/ashprenger-containers")
else ()
    include(FetchContent)
    FetchContent_Declare(ashprenger_containers
            GIT_REPOSITORY https://github.com/ashprenger/containers.git
            GIT_TAG main
            GIT_SHALLOW TRUE)
    FetchContent_MakeAvailable(ashprenger_containers)
endif ()

add_library(ashprenger_json INTERFACE
        include/ashprenger/json.hpp
        include/ashprenger/json/errors.hpp
        include/ashprenger/json/json.hpp
        include/ashprenger/json/object.hpp
        include/ashprenger/json/sax.hpp
        include/ashprenger/json/value.hpp
        include/ashprenger/version.hpp)
set_target_properties(ashprenger_json PROPERTIES EXPORT_NAME json)
target_include_directories(ashprenger_json INTERFACE
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)
target_compile_features(ashprenger_json INTERFACE cxx_std_20)
target_link_libraries(ashprenger_json INTERFACE ashprenger::containers)
add_library(ashprenger::json ALIAS ashprenger_json)

install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
        PATTERN ".DS_Store" EXCLUDE
        PATTERN "Thumbs.db" EXCLUDE
        PATTERN "*.swp" EXCLUDE)
install(TARGETS ashprenger_json EXPORT ashprenger-jsonTargets)
install(FILES LICENSE DESTINATION ${CMAKE_INSTALL_DOCDIR})
install(DIRECTORY docs/ DESTINATION ${CMAKE_INSTALL_DOCDIR} FILES_MATCHING PATTERN "*.md")

install(EXPORT ashprenger-jsonTargets
        NAMESPACE ashprenger::
        FILE ashprenger-jsonTargets.cmake
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ashprenger-json)

configure_package_config_file(cmake/ashprenger-jsonConfig.cmake.in
        "${CMAKE_CURRENT_BINARY_DIR}/ashprenger-jsonConfig.cmake"
        INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ashprenger-json)

write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/ashprenger-jsonConfigVersion.cmake"
        VERSION ${PROJECT_VERSION}
        COMPATIBILITY SameMinorVersion
        ARCH_INDEPENDENT)

install(FILES
        "${CMAKE_CURRENT_BINARY_DIR}/ashprenger-jsonConfig.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/ashprenger-jsonConfigVersion.cmake"
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ashprenger-json)

option(ASHPRENGER_BUILD_TESTS "Build the tests of the library" ${PROJECT_IS_TOP_LEVEL})
if (ASHPRENGER_BUILD_TESTS)
    enable_testing()
    add_executable(json_test tests/json_test.cpp)
    target_link_libraries(json_test PRIVATE ashprenger::json)
    add_test(NAME json_unit COMMAND json_test)
    add_test(NAME json_corpus COMMAND json_test ${CMAKE_CURRENT_SOURCE_DIR}/tests/json_corpus)
endif ()

option(ASHPRENGER_BUILD_FUZZERS "Build the libFuzzer targets (Clang only)" OFF)
if (ASHPRENGER_BUILD_FUZZERS AND CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    include(CheckCXXSourceCompiles)
    set(CMAKE_REQUIRED_FLAGS "-fsanitize=fuzzer")
    check_cxx_source_compiles(
        "extern \"C\" int LLVMFuzzerTestOneInput(const unsigned char*, unsigned long) { return 0; }"
        ASHPRENGER_HAS_LIBFUZZER)
    unset(CMAKE_REQUIRED_FLAGS)
    if (ASHPRENGER_HAS_LIBFUZZER)
        add_executable(json_fuzz tests/json_fuzz.cpp)
        target_link_libraries(json_fuzz PRIVATE ashprenger::json)
        target_compile_options(json_fuzz PRIVATE -fsanitize=fuzzer,address,undefined -fno-omit-frame-pointer)
        target_link_options(json_fuzz PRIVATE -fsanitize=fuzzer,address,undefined)
    else ()
        message(STATUS "json_fuzz is skipped: ${CMAKE_CXX_COMPILER} has no libFuzzer runtime")
    endif ()
endif ()

option(ASHPRENGER_BUILD_EXAMPLES "Build the examples" ${PROJECT_IS_TOP_LEVEL})
if (ASHPRENGER_BUILD_EXAMPLES)
    add_executable(example_json examples/json.cpp)
    target_link_libraries(example_json PRIVATE ashprenger::json)
endif ()
