## Cross compile Springlobby for windows on linux

    git clone -b master https://github.com/mxe/mxe.git
    cd mxe
    make settings.mk

edit settings.mk:

    MXE_TARGETS := i686-w64-mingw32

compile mxe:

    make wxwidgets

clone springlobbies git repo and configure

    git clone https://github.com/springlobby/springlobby/
    cd springlobby
    cmake -DCMAKE_TOOLCHAIN_FILE=../usr/i686-w64-mingw32/share/cmake/mxe-conf.cmake

compile

    make springlobby