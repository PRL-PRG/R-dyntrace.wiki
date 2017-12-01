# Configuration and building

## Requirements:

- `openssl 1.1.0`

Installing openssl on Ubuntu 16.04:

```sh
wget https://www.openssl.org/source/openssl-1.1.0f.tar.gz
tar xzvf openssl-1.1.0f.tar.gz
cd openssl-1.1.0f
./config -Wl,--enable-new-dtags,-rpath,'$(LIBRPATH)'
sudo make
sudo make install

openssl version -a
```

## Building

Getting the code:

```sh
git clone git@github.com:PRL-PRG/R-dyntrace.git
git clone git@github.com:PRL-PRG/promisedyntracer.git
```

Build the tracer:

```sh
cd R-dyntrace
./build
cd ..
```

Build the promise tracer lib:

```sh
R-dyntrace/bin/R CMD INSTALL promisedyntracer
```

Getting analysis scripts:

```sh
git@github.com:PRL-PRG/promise-dyntracing-experiment.git
```



## SSL PROBLEMS 

```
openssl version
wget https://www.openssl.org/source/openssl-1.1.0g.tar.gz
tar -zxf openssl-1.1.0g.tar.gz
cd openssl-1.1.0g
./configure
make
make test
sudo make install
cd ..
```