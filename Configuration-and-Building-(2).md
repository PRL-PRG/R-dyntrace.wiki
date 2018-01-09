# Configuration and building

## Requirements:

- `openssl 1.1.0`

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

## Running the tracer
```
library(promisedyntracer)

# db.sqlite should not exist yet
dyntracer <- create_dyntracer('db.sqlite', verbose=TRUE)

dyntrace(dyntracer, 2 + 2)

destroy_dyntracer(dyntracer)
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