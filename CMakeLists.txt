cmake_minimum_required(VERSION 3.0)

project(ps4_openorbis_test)

file(GLOB SOURCES source/*.c*)

add_executable(ps4_openorbis_test ${SOURCES})
add_self(ps4_openorbis_test)
add_pkg(ps4_openorbis_test ${CMAKE_SOURCE_DIR}/data "NEXO00001" "NEXORA HUB" "01.00")

# SDL2 is a static lib: it needs the PS4 system libs it calls into.
# Order matters for static linking, so SDL2 goes first inside the group.
target_link_libraries(ps4_openorbis_test
    -Wl,--start-group
    SDL2
    ScePad
    SceVideoOut
    SceAudioOut
    SceUserService
    SceSysmodule
    SceSystemService
    SceSysUtil
    SceNet
    SceNetCtl
    SceIme
    SceImeDialog
    SceMsgDialog
    SceCommonDialog
    SceFreeType
    -Wl,--end-group
)
