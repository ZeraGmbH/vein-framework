set(SOURCE_PROTO ${CMAKE_CURRENT_SOURCE_DIR}/netmessages.proto)

set(CMAKE_AUTOMOC OFF)
set(CMAKE_AUTORCC OFF)

PROTOBUF_GENERATE_CPP(PROTO_SRCS PROTO_HDRS ${SOURCE_PROTO})

add_library(zeraprotobuf SHARED
    ${PROTO_HDRS}
    ${PROTO_SRCS}
    # just for qt-creator display
    ${SOURCE_PROTO}
    )

target_link_libraries(zeraprotobuf
    PRIVATE
    ${Protobuf_LIBRARIES}
    )

# Since Fedora 45
message(STATUS "Found Protobuf (Module mode): v${Protobuf_VERSION}")
if(Protobuf_VERSION VERSION_GREATER_EQUAL "6.32")
    message(STATUS "Protobuf >= 6.32 detected: linking Abseil log_internal targets")
    find_package(absl CONFIG REQUIRED)
    target_link_libraries(zeraprotobuf
        PUBLIC
        absl::log_internal_check_op
        absl::log_internal_message
    )
endif()

target_include_directories(zeraprotobuf
    PUBLIC
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/zeraprotobuf>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
    )

set_target_properties(zeraprotobuf PROPERTIES OUTPUT_NAME "zera-protobuf")
set_target_properties(zeraprotobuf PROPERTIES VERSION ${PROJECT_VERSION})
set_target_properties(zeraprotobuf PROPERTIES SOVERSION ${PROJECT_VERSION_MAJOR})

export(TARGETS zeraprotobuf FILE VeinFrameworkTargets.cmake)
install(TARGETS zeraprotobuf
    EXPORT VeinFrameworkExport
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    )

install(
    FILES ${PROTO_HDRS}
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/zeraprotobuf
    )

