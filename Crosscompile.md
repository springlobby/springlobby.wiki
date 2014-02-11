We use [mxe](http://mxe.cc/) for crosscompiling springlobby. It is used on a buildbot to create the official builds of springlobby.

## install mxe

    git clone -b master https://github.com/mxe/mxe.git
    cd mxe
    make settings.mk

edit settings.mk:

    MXE_TARGETS := i686-w64-mingw32.static

compile mxe and required libs:

    make wxwidgets curl boost

## compile springlobby
clone springlobbies git repo and configure

    git clone --recursive https://github.com/springlobby/springlobby/
    cd springlobby
    cmake -DCMAKE_TOOLCHAIN_FILE=../usr/i686-w64-mingw32/share/cmake/mxe-conf.cmake

compile

    make springlobby
