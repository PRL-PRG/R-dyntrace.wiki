Run `bin/R`, then:

```R
id <- function(x) x
inc <- function(x) x + 1
rec <- function(f, x) if (x > 0) { f(x); Recall(f, x - 1) } else f(x)

trace.promises.r(id(1))
trace.promises.r(id(inc(1)))
trace.promises.r(rec(id, 3))
trace.promises.r(rec(print, 3))

trace.promises.sql(id(inc(1))) #writes to trace.sql

trace.promises.db(id(inc(1))) #writes to trace.sqlite
```