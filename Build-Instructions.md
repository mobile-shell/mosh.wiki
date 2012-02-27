Some build notes for various platforms.

# OSX #

Notes:

 * As of 2012.02.27
 * Tested on Snow Leopard and Lion

Quick notes. Adapt to your needs...

    brew install protobuf
    brew install boost
    git clone https://github.com/quentinmit/mosh.git
    cd mosh
    perl -pi -e 's{^AC_PREREQ.*}{AC_PREREQ([2.61])}' configure.ac
    ./autogen.sh
    ./configure
    perl -pi -e 's{-Werror}{}' src/frontend/Makefile
    make
    make install

## Clang ##

You can build with clang++. It may or may not help.

    CXX=clang++

# Athena #

You don't need to build here. It's in the `mosh-project` locker. `--server='athrun mosh_project mosh-server'`