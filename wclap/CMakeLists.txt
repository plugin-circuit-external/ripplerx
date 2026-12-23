# RipplerX as a WCLAP, see circuit-forge/cmake/circuit-forge.cmake for the two configurations.
cmake_minimum_required(VERSION 3.25)
project(ripplerx-wclap VERSION 1.5.18 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")

set(CIRCUIT_FORGE_JUCE_DEFINITIONS
    JucePlugin_Name="RipplerX" JucePlugin_Desc="RipplerX" JucePlugin_Manufacturer="Tilr"
    JucePlugin_VersionString="${PROJECT_VERSION}" JucePlugin_IsSynth=1 JucePlugin_WantsMidiInput=1
    JucePlugin_ProducesMidiOutput=0 JucePlugin_IsMidiEffect=0 JucePlugin_EditorRequiresKeyboardFocus=0)
include("${CIRCUIT_FORGE}/cmake/circuit-forge-juce.cmake")

set(ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
set(BUNDLE "${CMAKE_BINARY_DIR}/ripplerx.wclap")
file(GLOB_RECURSE RESOURCES "${ROOT}/resources/*.*")
list(SORT RESOURCES)
circuit_forge_binary_data(BINARY_DATA BinaryData ${RESOURCES})
file(GLOB DSP_SOURCES "${ROOT}/src/dsp/*.cpp")

add_library(ripplerx_processor OBJECT "${ROOT}/src/PluginProcessor.cpp" ${DSP_SOURCES}
    "${ROOT}/libs/MTS-ESP/Client/libMTSClient.cpp" ${BINARY_DATA})
target_include_directories(ripplerx_processor PUBLIC
    "${CMAKE_CURRENT_LIST_DIR}" "${CMAKE_CURRENT_LIST_DIR}/shim" "${CMAKE_CURRENT_BINARY_DIR}/generated"
    "${ROOT}/src" "${ROOT}/libs/MTS-ESP/Client")
target_compile_definitions(ripplerx_processor PUBLIC
    PROJECT_VERSION="${PROJECT_VERSION}" RIPPLERX_VERSION="${PROJECT_VERSION}" RIPPLERX_VERSION_NUMBER=0x10512
    $<$<NOT:$<STREQUAL:${CIRCUIT_FORGE_VARIANT},editor>>:RIPPLERX_HEADLESS=1>)
target_compile_options(ripplerx_processor PRIVATE -w)
target_link_libraries(ripplerx_processor PUBLIC circuit_forge_juce)

if(CIRCUIT_FORGE_VARIANT STREQUAL "editor")
    file(GLOB UI_SOURCES "${ROOT}/src/ui/*.cpp")
    set(FONTS "${CIRCUIT_FORGE}/.toolchains/fonts/DejaVuSans.ttf" "${CIRCUIT_FORGE}/.toolchains/fonts/DejaVuSans-Bold.ttf")
    circuit_forge_binary_data(WEB_FONTS WebFonts ${FONTS})
    add_executable(ripplerx_editor editor.cpp "${ROOT}/src/PluginEditor.cpp" ${UI_SOURCES} ${WEB_FONTS})
    target_compile_options(ripplerx_editor PRIVATE -w)
    target_link_libraries(ripplerx_editor PRIVATE ripplerx_processor)
    circuit_forge_editor(ripplerx_editor BUNDLE "${BUNDLE}" PAGE "${CMAKE_CURRENT_LIST_DIR}/index.html")
else()
    add_executable(ripplerx_module module.cpp "${CIRCUIT_FORGE}/modules/wclap_juce/plugin.cpp")
    target_link_libraries(ripplerx_module PRIVATE ripplerx_processor)
    circuit_forge_module(ripplerx_module BUNDLE "${BUNDLE}")
    add_custom_command(TARGET ripplerx_module POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy "${ROOT}/LICENSE" "${BUNDLE}/LICENSE" VERBATIM)
endif()
