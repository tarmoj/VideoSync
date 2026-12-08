cmake_minimum_required(VERSION 3.16)

project(VideoSync VERSION 0.2.10 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Build number within a release, e.g. 0.2.8+2. Bump it for re-uploads of the
# same version to the stores; reset to 0 when PROJECT_VERSION changes.
set(APP_BUILD_NUMBER 0 CACHE STRING "Build number within a release (0-99)")

# Android versionCode must be a strictly increasing integer for Play Store:
# MAJOR * 1000000 + MINOR * 10000 + PATCH * 100 + BUILD  (0.2.8+2 -> 20802)
foreach(part MINOR PATCH)
    if(PROJECT_VERSION_${part} GREATER 99)
        message(FATAL_ERROR "PROJECT_VERSION_${part} must be <= 99 for versionCode")
    endif()
endforeach()
if(NOT APP_BUILD_NUMBER MATCHES "^[0-9]+$" OR APP_BUILD_NUMBER GREATER 99)
    message(FATAL_ERROR "APP_BUILD_NUMBER must be an integer 0-99")
endif()
math(EXPR APP_ANDROID_VERSION_CODE
    "${PROJECT_VERSION_MAJOR} * 1000000 + ${PROJECT_VERSION_MINOR} * 10000 + ${PROJECT_VERSION_PATCH} * 100 + ${APP_BUILD_NUMBER}")

find_package(Qt6 REQUIRED COMPONENTS Quick Multimedia Network WebSockets)

qt_standard_project_setup(REQUIRES 6.8)


set(CMAKE_AUTORCC ON) #NB! without this resources are not included

qt_add_executable(appVideoSync
    main.cpp
    syncmanager.h
    syncmanager.cpp
    filehelper.h
    filehelper.cpp
)

if(APPLE AND NOT IOS)
    target_sources(appVideoSync PRIVATE images/VS.png)
    set_source_files_properties(images/VS.png PROPERTIES MACOSX_PACKAGE_LOCATION Resources)
endif()

qt_add_resources(appVideoSync "conf"
    PREFIX "/"
    FILES qtquickcontrols2.conf
)

qt_add_qml_module(appVideoSync
    URI VideoSync
    VERSION 1.0
    QML_FILES
        Main.qml
        RESOURCES resources.qrc
)

# Qt for iOS sets MACOSX_BUNDLE_GUI_IDENTIFIER automatically since Qt 6.1.
# If you are developing for iOS or macOS you should consider setting an
# explicit, fixed bundle identifier manually though.
set_target_properties(appVideoSync PROPERTIES
    MACOSX_BUNDLE_GUI_IDENTIFIER org.tarmoj.videosync
    MACOSX_BUNDLE_BUNDLE_VERSION ${PROJECT_VERSION}
    MACOSX_BUNDLE_SHORT_VERSION_STRING ${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
    MACOSX_BUNDLE TRUE
    WIN32_EXECUTABLE TRUE
)

if(APPLE AND NOT IOS)
    set_target_properties(appVideoSync PROPERTIES
        MACOSX_BUNDLE_ICON_FILE VS.png
    )
endif()

target_compile_definitions(appVideoSync PRIVATE APP_VERSION="${PROJECT_VERSION}")

target_link_libraries(appVideoSync
    PRIVATE Qt6::Quick Qt6::Multimedia Qt6::Network Qt6::WebSockets
)

if(IOS)
    target_sources(appVideoSync PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/ios/Assets.xcassets")
    set_source_files_properties("${CMAKE_CURRENT_SOURCE_DIR}/ios/Assets.xcassets" PROPERTIES
        MACOSX_PACKAGE_LOCATION Resources
    )

    # This command handles embedding and code signing of FFmpeg libraries
    qt_add_ios_ffmpeg_libraries(appVideoSync)

    set_target_properties(appVideoSync PROPERTIES
        MACOSX_BUNDLE_INFO_PLIST ${CMAKE_CURRENT_SOURCE_DIR}/ios/Info.plist
        XCODE_ATTRIBUTE_PRODUCT_BUNDLE_IDENTIFIER org.tarmoj.videosync
        XCODE_ATTRIBUTE_ASSETCATALOG_COMPILER_APPICON_NAME AppIcon
        XCODE_ATTRIBUTE_MARKETING_VERSION ${PROJECT_VERSION}
        XCODE_ATTRIBUTE_CURRENT_PROJECT_VERSION ${PROJECT_VERSION}
        QT_IOS_LAUNCH_SCREEN ${CMAKE_CURRENT_SOURCE_DIR}/ios/LaunchScreen.storyboard
        XCODE_ATTRIBUTE_CODE_SIGN_ENTITLEMENTS ${CMAKE_CURRENT_SOURCE_DIR}/ios/VideoSync.entitlements
    )
endif()

if(ANDROID)
    set_property(TARGET appVideoSync PROPERTY QT_ANDROID_PACKAGE_NAME org.tarmoj.videosync)
    set_property(TARGET appVideoSync PROPERTY QT_ANDROID_PACKAGE_SOURCE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/android)

    # androiddeployqt overwrites android:versionName/android:versionCode in the
    # packaged manifest with these, so the Android version follows PROJECT_VERSION.
    set_target_properties(appVideoSync PROPERTIES
        QT_ANDROID_VERSION_NAME "${PROJECT_VERSION}+${APP_BUILD_NUMBER}"
        QT_ANDROID_VERSION_CODE ${APP_ANDROID_VERSION_CODE}
    )
endif()

include(GNUInstallDirs)
install(TARGETS appVideoSync
    BUNDLE DESTINATION .
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
