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

        Apart from the promise tracer, there is also `debug`, `noop`, and `default`. The debug tracer prints out     `R_inspect` for encountered SEXPs, `default` prints out rudimentary information, and `noop` does exactly what it says on the tin.

    * Parameters for the promise tracer:

        `Rdt(some_code, tracer = "promise", output = "R", format = "trace", path = "trace.db", pretty.print = TRUE, overwrite = FALSE, synthetic.call.id = TRUE, indent.width = 4)`

        * `output` specifies where to print out the data gathered from the execution. This can be:

            * `"R"` - print to the R interpreter (default)
            * `"file"` - print to the file specified by `path`
            * `"DB"` - send to an SQLite database located at the path specified by `path`
            * `"R+DB"` - do both `"R"` and `"DB"`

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

        * `indent.width`` - number of spaces used for indentation (when pretty printing)