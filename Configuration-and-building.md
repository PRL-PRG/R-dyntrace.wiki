Magic incantations for configure scripts and building:

* Ubuntu 16.10 (Kondziu): 
    ```
    ./configure --with-blas --with-lapack --without-ICU --without-x \
                --without-tcltk --without-aqua --without-recommended-packages \
                --without-internal-tzcode --with-included-gettext --enable-rdt \
                CFLAGS="-g -O0"
    make clean
    make -j8 CFLAGS="-g -O0"
    ```

* Arch Linux (4.10.5-1-ARCH) (licekto+nohajc):
    
    ```
    ./configure --with-blas --with-lapack --without-ICU --without-x \
                --without-tcltk --without-aqua --without-recommended-packages \
                --without-internal-tzcode --with-included-gettext --enable-rdt
    ```
    (made by nohajc)