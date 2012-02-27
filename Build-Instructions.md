Some build notes for various platforms.

# OSX #

Notes:

 * As of 2012.02.27
 * Tested on Snow Leopard and Lion

Via homebrew: (here, have a formula. It seems to work)

    require 'formula'
    
    class Mosh < Formula
      url 'https://github.com/quentinmit/mosh/tarball/ac7cd3aa2bcaf04b1b8fdbb2d41289039ca94550'
      #homepage 'http://mosh.mit.edu/'
      homepage 'https://github.com/keithw/mosh/'
      md5 '328edd001ea64cb4c17eacdf91ab8087'
      depends_on 'protobuf'
      depends_on 'boost'
    
      def install
        # configure.ac erroniously specifies a too-new version of
        # autoconf. Whomp it.
        inreplace 'configure.ac', /AC_PREREQ.*/, 'AC_PREREQ([2.61])'
    
        # There are some boost related warnings in here. They don't seem
        # important, so ignore them.
        inreplace 'src/frontend/Makefile.am', '-Werror', ''
    
        # go go autotools
        system "./autogen.sh"
        system "./configure", "--prefix=#{prefix}"
        system "make install"
      end
    end


Or Manually: (adapt as needed)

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