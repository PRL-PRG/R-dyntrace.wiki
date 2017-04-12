Welcome to the R-dyntrace wiki!

Running the promise tracer:

* Convenience functions:

    * `trace.promises.r(expression)`
    * `trace.promises.file(expression, path="trace.txt")` 
    * `trace.promises.sql(expression, path="trace.sql")`
    * `trace.promises.db(expression, path="trace.sqlite")`
    * `trace.promises.both(expression, path="trace.sqlite")`

* Using Rdt raw:
    * The promise tracer is currently the default, so:
  
        `Rdt(some_code)`

    * To change the tracer, use the `tracer` parameter:

        `Rdt(some_code, tracer = "promises")`

        Apart from the promise tracer, there is also `debug`, `noop`, `specialsxp` and `default`:

            * The `debug` tracer prints out     `R_inspect` for encountered SEXPs, 
            * `default` prints out rudimentary information about each SEXP, 
            * `specialsxp` collects usage statistics about calls of special functions,
            * `noop` does exactly what it says on the tin.

    * Parameters for the promise tracer:

        `Rdt(some_code, tracer = "promise", output = CONSOLE, format = "trace", path = "trace.db", pretty.print = TRUE, overwrite = FALSE, synthetic.call.id = TRUE, indent.width = 4)`

        * `output` specifies where to print out the data gathered from the execution. This can be:

            * `CONSOLE` - print to the R interpreter (default, value = `'p'`)
            * `FILE` - print to the file specified by `path` (value = `'f'`)
            * `DB` - send to an SQLite database located at the path specified by `path` (value = `'d'`)
            * a vector containig the values above, eg. `c(CONSOLE,DB)` (it's order sensitive, and you can replicate outputs, but the latter is not tested).

        * `format` specifies how the data will be formatted. This can be:

            * `"trace"` - a fairly concise trace format, with different syntax for each type of encountered SEXP (default)
            * `"SQL"` - creates a set of tables and then a set of SQL queries gathering data from encountered SEXPs
            * `"both"` - `"SQL"` and `"trace"` (the trace output is treated as a comment for the SQL output)

        * `path` - path defining where the output is going to be written for `"DB"` and `"file"` output options (default: `"trace.db"`)
        * `pretty.print`  - (`TRUE`/`FALSE`) more verbose, but more human readable representation of the output (default). For `"SQL"` this means aligning complex expressions and for `"trace"` this means using indentation.
        * `overwrite` - (`TRUE`/`FALSE`):

            * for `"file"` output: overwrite the existing file or append to it (default: append)
            * for `"DB"` and `"R+DB"`: remove old database and create a new one or write into the old database (default: re-use)
            * note: when overwrite is set to FALSE, other Rdt options are ignored

        * `synthetic.call.id` - (`TRUE`/`FALSE`) generate synthetic IDs for function calls/applications (default) or use SEXP pointers as their IDs.

        * `indent.width` - number of spaces used for indentation (when pretty printing)
        * `include.configuration` - include configuration when rendering output (eg. create tables statements for SQL)
        * `reload.state` - if not overwriting, then try to read the state of the tracer (function ids, promise ids etc.) out of the existing output, so that when new output gets appended, it's all consistent.

Tracing vignettes:

We have a number of convenience functions for executing other functions (executors) on vignettes. This can be used to trace all vignettes for a specific library or set of libraries.

* Convenience functions for wrapping executor functions with boilerplate code. The executor function will be wrapped in a closure. That closure will run the executor, passing it the code of the vignette. The closure has additional arguments that can be used to get information about vignettes before running the executor though.

    * `wrap.executor(executor)` - wraps the executor in a closure, the closure prints out information about the vingette when executing it (name, package of origin).
    * `wrap.session.executor(executor)` - likewise, but on first execution it passes `overwrite=TRUE` to the executor, and `overwrite=FALSE` on all subsequent executions.

* Functions for running vignettes:

    * `run.all.vignettes.from.package(package, executor)`
       
       Example: `run.all.vignettes.from.package("grid", wrap.session.executor(trace.promises.sql))`

    * `run.all.vignettes.from.packages(packages, executor)`

       Example: `run.all.vignettes.from.packages(c("grid","dplyr"), wrap.session.executor(trace.promises.sql))`

    * `run.all.vignettes.from.all.packages(executor)`

       Example: `run.all.vignettes.from.all.packages(wrap.session.executor(trace.promises.sql))`