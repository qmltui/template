cmake_minimum_required(VERSION 3.21)
project(my_app VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Place executables and FetchContent shared libraries (QmlTui*.dll on Windows,
# plus qmltui-runner) in a single bin/ directory.
if(NOT DEFINED CMAKE_RUNTIME_OUTPUT_DIRECTORY)
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
endif()

find_package(Qt6 6.8 REQUIRED COMPONENTS Core Qml)
qt_standard_project_setup(REQUIRES 6.8)
include(CTest)
include(GNUInstallDirs)

# Use an installed QmlTui package when available (unless overridden with
# -DFETCHCONTENT_SOURCE_DIR_QMLTUI=<path>), otherwise fetch from GitHub.
if(NOT FETCHCONTENT_SOURCE_DIR_QMLTUI)
    find_package(QmlTui 0.6 QUIET COMPONENTS Core Controls OPTIONAL_COMPONENTS Runner)
endif()

if(NOT TARGET QmlTui::Core)
    include(FetchContent)
    FetchContent_Declare(
        QmlTui
        GIT_REPOSITORY https://github.com/qmltui/qmltui.git
        GIT_TAG        main # Pin a release tag (e.g. v0.6.0) once published
        GIT_SHALLOW    TRUE
    )
    FetchContent_MakeAvailable(QmlTui)
endif()

set(QT_QML_GENERATE_QMLLS_INI ON)

# Order QmlTui's build-tree QML metadata before qmlcachegen/qmllint when built
# from source; find_package(QmlTui) provides IMPORTED targets and configures
# QT_QML_IMPORT_PATH automatically instead.
set(_app_qml_dependencies)
get_target_property(_qmltui_imported QmlTui::Core IMPORTED)
if(NOT _qmltui_imported)
    list(APPEND _app_qml_dependencies
        DEPENDENCIES
            TARGET QmlTui::Core
            TARGET QmlTui::Controls
    )
endif()
unset(_qmltui_imported)

# Expose qml/*.qml files at the module root so loadFromModule("MyApp", "Main")
# and unqualified sibling component lookups work cleanly under Qt's QTP0001.
set_source_files_properties(qml/Main.qml PROPERTIES
    QT_RESOURCE_ALIAS Main.qml
)

qt_add_executable(my_app
    src/main.cpp
)

qt_add_qml_module(my_app
    URI MyApp
    SOURCES
        src/AppController.h
        src/AppController.cpp
    QML_FILES
        qml/Main.qml
    ${_app_qml_dependencies}
)
unset(_app_qml_dependencies)

# Generated QML type registrations include QML_ELEMENT headers by bare filename.
target_include_directories(my_app PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/src"
)

target_link_libraries(my_app PRIVATE
    Qt6::Core
    Qt6::Qml
    QmlTui::Core
    QmlTui::Controls
)

if(COMMAND qmltui_wasm_app)
    qmltui_wasm_app(my_app)
endif()

# Install & LGPL-3.0 runtime deployment.
# Runtime bundling defaults ON for native shared desktop builds and OFF for
# cross-compiles (such as Yocto), WebAssembly, and static Qt builds.
set(_my_app_default_deploy ON)
if(EMSCRIPTEN OR CMAKE_CROSSCOMPILING OR NOT QT6_IS_SHARED_LIBS_BUILD)
    set(_my_app_default_deploy OFF)
endif()
option(MY_APP_DEPLOY_RUNTIME
    "Bundle Qt and QmlTui runtime dependencies during cmake --install"
    ${_my_app_default_deploy}
)
unset(_my_app_default_deploy)

if(NOT EMSCRIPTEN)
    if(NOT CMAKE_SKIP_INSTALL_RPATH AND NOT CMAKE_SKIP_RPATH)
        if(APPLE)
            set_target_properties(my_app PROPERTIES
                INSTALL_RPATH "@executable_path/../${CMAKE_INSTALL_LIBDIR}"
            )
        elseif(UNIX)
            set_target_properties(my_app PROPERTIES
                INSTALL_RPATH "$ORIGIN/../${CMAKE_INSTALL_LIBDIR}"
            )
        endif()
    endif()

    install(TARGETS my_app
        RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
    )

    install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE"
        DESTINATION "${CMAKE_INSTALL_DATADIR}/licenses/my_app"
    )
    if(QmlTui_LICENSE_FILES)
        install(FILES ${QmlTui_LICENSE_FILES}
            DESTINATION "${CMAKE_INSTALL_DATADIR}/licenses/QmlTui"
        )
    endif()

    if(MY_APP_DEPLOY_RUNTIME)
        set(_my_app_deploy_extra_args)
        if(Qt6_VERSION VERSION_GREATER_EQUAL "6.10.0")
            # NO_PLUGINS + EXCLUDE_PLUGIN_TYPES qmltooling (Qt 6.10+) stops
            # qmltooling debugger plugins from pulling Qt6::Gui/Qt6::Quick into
            # headless apps (both on Linux and Windows windeployqt) while still
            # deploying QmlTui QML modules via qt_deploy_qml_imports(). If you
            # add QmlTui::Image or HTTPS TLS, drop NO_PLUGINS and keep
            # EXCLUDE_PLUGIN_TYPES qmltooling.
            list(APPEND _my_app_deploy_extra_args
                NO_PLUGINS
                EXCLUDE_PLUGIN_TYPES qmltooling
            )
        elseif(WIN32)
            # Qt 6.8-6.9 lacks NO_PLUGINS / EXCLUDE_PLUGIN_TYPES on
            # qt_generate_deploy_qml_app_script(); pass --skip-plugin-types to
            # windeployqt so qmltooling does not pull Qt6Gui/Qt6Quick and fail
            # looking for a GUI platform plugin.
            list(APPEND _my_app_deploy_extra_args
                DEPLOY_TOOL_OPTIONS
                    --skip-plugin-types qmltooling,networkinformation,tls
                    --no-plugins
                    --no-opengl-sw
                    --no-system-d3d-compiler
            )
        endif()
        # Exclude core C runtime / dynamic loader libs on Linux when building
        # against a distro-installed Qt under /usr (where Qt's deploy script
        # cannot ignore /usr/lib).
        if(UNIX AND NOT APPLE)
            list(APPEND _my_app_deploy_extra_args
                PRE_EXCLUDE_REGEXES
                    "^ld-linux"
                    "^libc[.]so"
                    "^libm[.]so"
                    "^libdl[.]so"
                    "^libpthread[.]so"
                    "^librt[.]so"
                    "^libresolv[.]so"
            )
        endif()

        qt_generate_deploy_qml_app_script(
            TARGET my_app
            OUTPUT_SCRIPT deploy_script
            NO_TRANSLATIONS
            NO_UNSUPPORTED_PLATFORM_ERROR
            DEPLOY_USER_QML_MODULES_ON_UNSUPPORTED_PLATFORM
            ${_my_app_deploy_extra_args}
        )
        unset(_my_app_deploy_extra_args)
        install(SCRIPT "${deploy_script}")
    endif()
endif()

if(BUILD_TESTING AND TARGET QmlTui::Runner)
    target_link_libraries(my_app PRIVATE QmlTui::Runner)
    qmltui_scenario_editor_support()
    qmltui_add_scenario(
        NAME my_app_smoke
        TARGET my_app
        SCRIPT "${CMAKE_CURRENT_SOURCE_DIR}/tests/test_smoke.js"
        COLUMNS 80
        ROWS 24
        CLOCK VIRTUAL
    )
endif()
