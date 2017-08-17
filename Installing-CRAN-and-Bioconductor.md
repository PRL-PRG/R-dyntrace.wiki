CRAN
====

Installing system dependencies
------------------------------

http://statmath.wu.ac.at/AASC/debian/

Downloading packages from CRAN
------------------------------

The directory where we want to download CRAN is `$CRAN_DIR`. This is not the directory where it is going to be installed, just where our local repository will be located.

```sh
$ cd $CRAN_DIR
$ rsync -rtlzv --delete cran.r-project.org::CRAN/src/contrib .
```

Installing Packages
-------------------

Before running R, make sure you have `DISPLAY` set for an available X server, some packages need it; so if you are running on a remote server, you can do:

```sh
nohup Xvfb :6 -screen 0 1280x1024x24 >/dev/null 2>&1 &
export DISPLAY=:6
```

Create a fresh directory where packages should be installed, eg. `/data/R/libs/`.
Set your `R_LIBS` to point to that directory:

```sh
export R_LIBS=/data/R/libs/
```

(TODO: set this variable in `run_vignettes.sh` etc. and add it to metadata)

Then open up R and:

```R
curls <- "file:///data/R/libs"         # where to get the packages from -- local directory
ap <- available.packages(contriburl=curls)    # list of all available packages from the local mirror
install.packages(
  pkgs=ap[,"Package"],                        # installs all available packages 
  contriburl=curls,    
  lib="/data/R/libs/",                        # where to install packages to
  Ncpus=20,                                   # run in parallel using 20 cores
  keep_outputs=T,                             # keeps outputs in ".out" files in current directory
  INSTALL_opts="--byte-compile"               # byte-compile packages
)
```

Some packages will fail to install. Sometimes package dependencies are not fully specified and some packages may fail to install because of it. We can try repeatedly to install not-yet-installed packages until a fixpoint. You can get a list of installed packages using:

```R
installed.packages() 
```

Bioconductor
============

The directory where we want to install Bioconductor is `$BIOC_DIR`. This is not the directory where it is going to be installed, just where our local repository will be located.

```sh
$ cd $BIOC_DIR
rsync -zrtlv --delete master.bioconductor.org::release BIOC/packages/release
rsync -zrtlv --delete master.bioconductor.org::devel/bioc BIOC/packages/devel
```

Sources
=======

1. Tomaš the All-knowing
2. https://www.bioconductor.org/about/mirrors/mirror-how-to/