set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-fno-rtti>)
find_package(cxx REQUIRED CONFIG)
add_subdirectory(external)
set(ZNN_PLUGIN_SUPPORT_SOURCES
    process/self.cpp
    process/maps.cpp
    process/bti.cpp
    process/code_patch.cpp
    process/code_protect.cpp
    process/code_write.cpp
    process/mem_query.cpp
    process/got_patch.cpp
)
add_library(zn_plugin_support STATIC ${ZNN_PLUGIN_SUPPORT_SOURCES})
target_compile_options(zn_plugin_support PRIVATE -fexceptions -funwind-tables)
target_include_directories(zn_plugin_support PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(zn_plugin_support PUBLIC cxx::cxx)

set(ZNN_COMMON_RUNTIME_LIBS log dl zn_plugin_support c++abi unwind)

add_library(zn_inline_whale SHARED
    hook/backend/whale.cpp
    hook/plugin_bind.cpp
    "${ZNN_METADATA_DIR}/inline.cpp"
)
set_target_properties(zn_inline_whale PROPERTIES
    OUTPUT_NAME "inline_whale"
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/dist/${ANDROID_ABI}"
)
set(version_script "${CMAKE_CURRENT_SOURCE_DIR}/hook/inline_plugin.map")
target_include_directories(zn_inline_whale PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/external/whale
)
target_link_libraries(zn_inline_whale PRIVATE whale ${ZNN_COMMON_RUNTIME_LIBS})
target_link_options(zn_inline_whale PRIVATE
    -Wl,-z,max-page-size=16384
    -Wl,-z,common-page-size=16384
    -Wl,--undefined=znn_plugin_metadata
    -Wl,-z,nodelete
    -Wl,--exclude-libs,ALL
    "-Wl,--version-script=${version_script}"
)
set_property(TARGET zn_inline_whale APPEND PROPERTY LINK_DEPENDS "${version_script}")
target_compile_options(zn_inline_whale PRIVATE -Wall -Wextra -fvisibility=hidden -fvisibility-inlines-hidden)
target_compile_options(zn_inline_whale PRIVATE -funwind-tables)
target_link_options(zn_inline_whale PRIVATE -Wl,--eh-frame-hdr)
if (CMAKE_STRIP)
    add_custom_command(TARGET zn_inline_whale POST_BUILD
        COMMAND "${CMAKE_STRIP}" --strip-unneeded "$<TARGET_FILE:zn_inline_whale>"
        VERBATIM)
endif ()

add_custom_target(plugins ALL DEPENDS zn_inline_whale)
