Some build notes for various platforms.

# OSX #

Notes:

 * As of 2012.02.27
 * Tested on Snow Leopard and Lion
 * `clang++` works.
 * `g++` and `llvm-g++` have an issue with boost that require you to remove the `-Werror` from the build.

A homebrew recipe may be found in https://github.com/directionless/homebrew/blob/master/Library/Formula/mobile-shell.rb

Or Manually: (adapt as needed)

    brew install protobuf
    brew install boost
    brew install pkg-config

    git clone https://github.com/keithw/mosh.git
    cd mosh
    ./autogen.sh
    ./configure
    make
    make install

## Clang ##

You can build with clang++. It may or may not help.

    CXX=clang++

# Athena #

You don't need to build here. It's in the `mosh-project` locker. `--server='athrun mosh_project mosh-server'`