**For an example, see `src/library/rdt/src/rdt_noop.cpp`.**

## Adding a new hook

1. Add a new function pointer to `struct rdt_handler` in _src/main/rdtrace.h_. Its name has to start with `probe_`.
2. Place the hook in the interpreter using `RDT_HOOK` macro which takes the probe name and its arguments.
3. Provide the hook implementation. It goes into the tracer structure as a static method declared using the `DECL_HOOK` macro.
4. Enable the hook by adding it to the list of arguments of `REGISTER_HOOKS` macro (usually in `setup_*_tracing` function). This macro returns an initialized `rdt_handler`. You just provide the tracer name and the probe names. Order does not matter and you don't have to enable all existing hooks. The ones you don't mention are set to NULL automatically.

## Adding a new tracer
1. Create a structure with a name you choose for the tracer.
2. Add hook implementations to it as static methods using the `DECL_HOOK` macro.
3. Enable those hooks using the `REGISTER_HOOKS` macro. First argument is the tracer structure name, the rest are the hooks with `tr::` prepended. `tr` is just a `typedef` alias of the tracer structure created inside the macro to avoid repetition.
