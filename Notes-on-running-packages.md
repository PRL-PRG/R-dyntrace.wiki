(WIP)
=====

```
export _R_CHECK_ALWAYS_LOG_VIGNETTE_OUTPUT_=TRUE
```



```bash
bin/R CMD check \
 -o data/check/ \
 --no-install \
 PATH_TO_PKG 
```

```
--no-examples
--no-vignettes
--no-tests

```