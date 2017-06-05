Magic incantations for configure scripts and building:

* Ubuntu 16.10 (kondziu): 
    ```
    export CPPFLAGS="-g3 -O0 -ggdb"
    export CFLAGS="-g3 -O0 -ggdb"
    export R_KEEP_PKG_SOURCE=yes

    ./configure --with-blas --with-lapack --without-ICU --without-x \
                --without-tcltk --without-aqua --without-recommended-packages \
                --without-internal-tzcode --with-included-gettext --enable-rdt
    make clean
    make -j8

    cd rdt-plugins/promises
    make clean
    cmake .
    make
    cd ../..
    ```

* Arch Linux (4.10.5-1-ARCH) (licekto+nohajc):
    
    ```
    ./configure --with-blas --with-lapack --without-ICU --without-x \
                --without-tcltk --without-aqua --without-recommended-packages \
                --without-internal-tzcode --with-included-gettext --enable-rdt
    ```

* OSX 10.12 using Apple clang (fikovnik):
  
  ```
  CFLAGS="-O0 -gdwarf-4 -g3" ./configure --with-blas --with-lapack --without-ICU --without-x --without-tcltk --without-aqua --without-recommended-packages --without-internal-tzcode --enable-rdt  
  make
  ```

* Ubuntu (ginger)

    ```
    export CXX="g++ -std=c++14"

    ./configure --with-blas --with-lapack --without-ICU --without-x \
                --without-tcltk --without-aqua --without-recommended-packages \
                --without-internal-tzcode --with-included-gettext --enable-rdt \
                CFLAGS="-g -O0"
    make clean
    make -j8 CFLAGS="-g -O0"

    cd rdt-plugins/promises
    make clean
    cmake .
    make -j8 CFLAGS="-g -O0"
    cd ../..
    ```

    Explanation: for some reason, the `-std=...` flag is not passed

Dependencies
------------

libcurl (libcurl4-gnutls)