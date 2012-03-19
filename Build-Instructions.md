Most of this is noted in the main README. But here are some additional bits.

# OSX #

 * Should be in ports as "mosh" and homebrew as "mobile-shell"
 * Tested on Snow Leopard and Lion
 * `clang++` works. (`export CXX=clang++`)
 * You may need a newer autoconf to build from master. But the tarballs are fine.

Manually: (adapt as needed)

    brew install protobuf
    brew install boost
    brew install pkg-config

    git clone https://github.com/keithw/mosh.git
    cd mosh
    ./autogen.sh
    ./configure
    make
    make install

# Athena #

You don't need to build here. It's in the `mosh-project` locker. `--server='athrun mosh_project mosh-server'`