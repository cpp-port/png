cmake_minimum_required(VERSION 3.24)
project(png_formula LANGUAGES C)
include(../Jammy.cmake)

imaging_source(port_png 8f9417b55d48b4053f5542bf67d41c6f726d7f0d
    37f6a3017621b55b87e24d6e5b6618fb6b2608ad6539851cd648aad0aa4380dd)

# Preserve the port_png ABI and ca2-prefixed headers from 8f9417b.
set(sources png.c pngerror.c pngget.c pngmem.c pngpread.c pngread.c pngrio.c
    pngrtran.c pngrutil.c pngset.c pngtrans.c pngwio.c pngwrite.c pngwtran.c pngwutil.c)
if(CMAKE_SYSTEM_PROCESSOR MATCHES "^(aarch64|arm64|ARM64)$")
    list(APPEND sources arm/arm_init.c arm/filter_neon_intrinsics.c arm/palette_neon_intrinsics.c)
endif()
list(TRANSFORM sources PREPEND "${port_png_SOURCE_DIR}/")
add_library(port_png SHARED ${sources})
target_include_directories(port_png PUBLIC "${port_png_SOURCE_DIR}/include" "${config}/port_png"
    PRIVATE "${port_png_SOURCE_DIR}" "${port_png_SOURCE_DIR}/include/port_png")
target_link_libraries(port_png PRIVATE ZLIB::ZLIB m)
add_custom_target(png_build DEPENDS port_png)
install(TARGETS port_png LIBRARY DESTINATION binary)
install(DIRECTORY "${port_png_SOURCE_DIR}/include/" DESTINATION include)
install(FILES "${config}/port_png/pngconf.h" "${config}/port_png/pnglibconf.h" DESTINATION include/port_png)
install(FILES "${port_png_SOURCE_DIR}/LICENSE" DESTINATION share/licenses/png)
if(PROJECT_IS_TOP_LEVEL)
    imaging_install_runtime(port_png)
endif()
