## Adding a new hook

1. Add a new function pointer to `struct rdt_handler` in _src/main/rdtrace.h_. Its name has to start with `probe_`.
2. Place the hook in the interpreter using `RDT_HOOK` macro which takes the probe name and its arguments.
3. Provide the hook implementation. It goes into the tracer structure as a static method declared using the DECL_HOOK macro.
4. Enable the hook by adding it to the list of arguments of `REGISTER_HOOKS` macro (usually in `setup_*_tracing` function). This macro returns an initialized `rdt_handler`. You just provide the tracer name and the probe names. Order does not matter and you don't have to enable all existing hooks. The ones you don't mention are set to NULL automatically.

## Adding a new tracer
_TODO_