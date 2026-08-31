cmake_minimum_required(VERSION 3.20)
project(PowerHelper VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

# ============================================================
# PowerHelper — Markdown 文档阅读器 (独立仓库, 协议 LGPL-2.1)
#   1) PowerHelperCore      阅读器核心 (默认 SHARED; 独立模式 STATIC)
#   2) PowerHelperBridgeLib 集成依赖库 (STATIC, PowerHelper::Bridge):
#      定位/拉起外壳 EXE + 默认文档目录 + 目标分类 (宿主经此依赖)
#   3) PowerHelper          外壳 EXE (GUI 阅读器 + CLI)
# 依赖: Qt6 + cmark-gfm + webview2 + spdlog (vcpkg) +
#       CrashTrackerHandleLib / CommonLoggerCPP (git submodule)
# ============================================================

# 独立 EXE 模式 (静态 Qt, POWERHELPER_STANDALONE_ONLY=ON 独立预设)
option(POWERHELPER_STANDALONE_ONLY "PowerHelper standalone static-Qt EXE build" OFF)

if(POWERHELPER_STANDALONE_ONLY)
    set(PH_CORE_LINKAGE STATIC)
    add_compile_definitions(POWERHELPER_STATIC)
else()
    set(PH_CORE_LINKAGE SHARED)
endif()

find_package(Qt6 REQUIRED COMPONENTS Core Widgets)
find_package(cmark-gfm REQUIRED)
find_package(cmark-gfm-extensions REQUIRED)
find_package(spdlog CONFIG REQUIRED)
if(WIN32)
    find_package(unofficial-webview2 CONFIG REQUIRED)
endif()

# 依赖 submodule: 独立构建时自动引入; 宿主已提供 target 时跳过 (避免重复定义)
if(NOT TARGET CrashTrackerHandleLib)
    add_subdirectory(CrashTrackerHandleLib)
endif()
if(NOT TARGET CommonLoggerCPP)
    add_subdirectory(CommonLoggerCPP)
endif()

# ============================================================
# 版本资源: 为 EXE/DLL 写入 VERSIONINFO (自包含实现, 独立仓库函数名
# ph_add_version_info, 与主工程 nsum_add_version_info 逻辑相同)
# ============================================================
set(PH_VERSION_TEMPLATE "${CMAKE_CURRENT_SOURCE_DIR}/resources/version.rc.in")

function(ph_add_version_info target desc product icon)
    if(NOT TARGET ${target})
        return()
    endif()
    get_target_property(_ph_type ${target} TYPE)
    if(_ph_type STREQUAL "EXECUTABLE")
        set(_ph_filetype "VFT_APP")
        set(_ph_original "${target}.exe")
    else()
        set(_ph_filetype "VFT_DLL")
        set(_ph_original "${target}.dll")
    endif()

    set(_ph_rc "${CMAKE_CURRENT_BINARY_DIR}/version_${target}.rc")
    file(READ "${PH_VERSION_TEMPLATE}" _ph_content)
    string(REPLACE "@NSUM_VER_MAJOR@" "${PROJECT_VERSION_MAJOR}" _ph_content "${_ph_content}")
    string(REPLACE "@NSUM_VER_MINOR@" "${PROJECT_VERSION_MINOR}" _ph_content "${_ph_content}")
    string(REPLACE "@NSUM_VER_PATCH@" "${PROJECT_VERSION_PATCH}" _ph_content "${_ph_content}")
    string(REPLACE "@NSUM_VERSION@" "${PROJECT_VERSION}" _ph_content "${_ph_content}")
    string(REPLACE "@NSUM_DESC@" "${desc}" _ph_content "${_ph_content}")
    string(REPLACE "@NSUM_PRODUCT@" "${product}" _ph_content "${_ph_content}")
    string(REPLACE "@NSUM_INTERNAL@" "${target}" _ph_content "${_ph_content}")
    string(REPLACE "@NSUM_ORIGINAL@" "${_ph_original}" _ph_content "${_ph_content}")
    string(REPLACE "@NSUM_FILETYPE@" "${_ph_filetype}" _ph_content "${_ph_content}")
    if(icon AND EXISTS "${icon}")
        string(REPLACE "@NSUM_ICON_BLOCK@" "IDI_ICON1 ICON \"${icon}\"" _ph_content "${_ph_content}")
    else()
        string(REPLACE "@NSUM_ICON_BLOCK@" "" _ph_content "${_ph_content}")
    endif()
    set(_ph_utf8bom "")
    string(ASCII 239 187 191 _ph_utf8bom)
    file(WRITE "${_ph_rc}" "${_ph_utf8bom}${_ph_content}")
    target_sources(${target} PRIVATE "${_ph_rc}")
endfunction()

# ============================================================
# PowerHelperCore: 阅读器核心 (默认 SHARED; 独立模式 STATIC)
# ============================================================
add_library(PowerHelperCore ${PH_CORE_LINKAGE}
    core/src/markdown_renderer.cpp
    core/src/markdown_viewer.cpp
    core/src/doc_group.cpp
        core/include/markdown_renderer.h
        core/include/markdown_viewer.h
        core/include/doc_group.h
        core/include/powerhelper_export.h
)
target_include_directories(PowerHelperCore
    PUBLIC  core/include
    PRIVATE core/src
)
target_link_libraries(PowerHelperCore
    PUBLIC
        Qt6::Core
        Qt6::Widgets
        libcmark-gfm
        libcmark-gfm-extensions
)
if(WIN32)
    target_link_libraries(PowerHelperCore
        PUBLIC unofficial::webview2::webview2
    )
endif()

# ============================================================
# PowerHelperBridgeLib: 集成依赖库 (STATIC, PowerHelper::Bridge)
# 经 NeoCore 依赖链进入宿主 (主程序/GUIWorker/编辑器), 
# 提供定位外壳 EXE / 拉起阅读器 / 默认文档目录 / 目标分类
# ============================================================
add_library(PowerHelperBridgeLib STATIC
    bridge/src/powerhelper_bridge.cpp
        bridge/include/powerhelper_bridge.h
)
target_include_directories(PowerHelperBridgeLib
    PUBLIC  bridge/include
    PRIVATE bridge/src
)
target_link_libraries(PowerHelperBridgeLib
    PUBLIC Qt6::Core Qt6::Widgets
)

# ============================================================
# PowerHelper: 外壳 EXE (GUI 阅读器 + CLI)
# 控制台子系统 (与主程序同款): CLI 模式 stdout 原生连接控制台;
# GUI 模式在 main 内 AttachConsole 失败时 FreeConsole 释放终端
# ============================================================
add_executable(PowerHelper
    app/main.cpp
    app/powerhelper_cli.cpp
    app/powerhelper_cli.h
    app/reader_window.cpp
    app/reader_window.h
)
target_include_directories(PowerHelper
    PRIVATE app
    PRIVATE core/include
)
target_link_libraries(PowerHelper
    PRIVATE
        PowerHelperCore
        PowerHelperBridgeLib
        CrashTrackerHandleLib
        CommonLoggerCPP
        Qt6::Core
        Qt6::Widgets
)
ph_add_version_info(PowerHelper
    "PowerHelper - Markdown 文档阅读器"
    "PowerHelper"
    "${CMAKE_CURRENT_SOURCE_DIR}/PR.ico")

if(WIN32 AND NOT POWERHELPER_STANDALONE_ONLY)
    # 常规模式: 核心 DLL 随外壳 EXE 部署
    add_custom_command(TARGET PowerHelper POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE:PowerHelperCore>" "$<TARGET_FILE_DIR:PowerHelper>/"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE:libcmark-gfm>" "$<TARGET_FILE_DIR:PowerHelper>/"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE:libcmark-gfm-extensions>" "$<TARGET_FILE_DIR:PowerHelper>/"
        COMMENT "PowerHelper: deploy core dlls"
    )
    get_target_property(_ph_qmake Qt6::qmake IMPORTED_LOCATION)
    if(_ph_qmake)
        get_filename_component(_ph_qt_bin "${_ph_qmake}" DIRECTORY)
        find_program(_PH_WINDEPLOYQT NAMES windeployqt PATHS "${_ph_qt_bin}" NO_DEFAULT_PATH)
        if(_PH_WINDEPLOYQT)
            add_custom_command(TARGET PowerHelper POST_BUILD
                COMMAND "${_PH_WINDEPLOYQT}" \"$<TARGET_FILE:PowerHelper>\"
                    --no-translations --no-opengl-sw --no-compiler-runtime --no-system-d3d-compiler
                COMMENT "windeployqt PowerHelper..."
            )
        endif()
    endif()
endif()

# 渲染器手动测试 (EXCLUDE_FROM_ALL)
add_executable(ph_rendertest EXCLUDE_FROM_ALL
    test/render_test.cpp
)
target_link_libraries(ph_rendertest
    PRIVATE PowerHelperCore Qt6::Core
)
if(WIN32 AND NOT POWERHELPER_STANDALONE_ONLY)
    add_custom_command(TARGET ph_rendertest POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE:PowerHelperCore>" "$<TARGET_FILE_DIR:ph_rendertest>/"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE:libcmark-gfm>" "$<TARGET_FILE_DIR:ph_rendertest>/"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE:libcmark-gfm-extensions>" "$<TARGET_FILE_DIR:ph_rendertest>/"
        COMMENT "ph_rendertest: deploy core dlls"
    )
endif()