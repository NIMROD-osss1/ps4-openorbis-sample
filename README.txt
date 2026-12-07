NEXORA HUB v1 prototype overlay

Contains:
- source/main.cpp: SDL2 graphical splash/menu prototype
- data/nexora-logo.bmp: supplied NEXORA artwork converted to BMP
- CMakeLists.txt: packages the data folder and links SDL2

Apply these files to the root of your fork, replacing CMakeLists.txt and
source/main.cpp, and keeping data/nexora-logo.bmp at the exact path.

The program expects SDL2 to be installed in the PacBrew OpenOrbis portlibs.
The four bottom tiles are visual placeholders only; Telegram links and real
menu navigation are not implemented in this first prototype.

Build command from the sample README:
mkdir cmake-build && cd cmake-build
source /opt/pacbrew/ps4/openorbis/ps4vars.sh
openorbis-cmake -G "Unix Makefiles" ../
make ps4_openorbis_test_pkg
