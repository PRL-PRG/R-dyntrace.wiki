## Promise tracer hooks
Generally, each promise tracer hook's implementation consists of three phases:
1. Extract and gather information from given `SEXP` arguments.
2. Change tracer state (optional)
3. Output information from step 1 in a chosen format

Example (simplified):
```C++
// Triggered when entering function evaluation.
DECL_HOOK(function_entry)(const SEXP call, const SEXP op, const SEXP rho) {
    call_info_t info = rec.function_entry_get_info(call, op, rho);

    // Push function ID on function stack
    STATE(fun_stack).push(info.call_id);

    rec.function_entry_process(info);

    auto & fresh_promises = STATE(fresh_promises);
    // Associate promises with call ID
    for (auto arg_ref : info.arguments.all()) {
        const arg_t & argument = arg_ref.get();
        auto & promise = get<2>(argument);
        auto it = fresh_promises.find(promise);

        if (it != fresh_promises.end()) {
            STATE(promise_origin)[promise] = info.call_id;
            fresh_promises.erase(it);
        }
    }
}
```

Notice the two lines where methods of `rec` object are called. This is the way we delegate the info extraction (1) and outputting (3) to a `recorder_t` class.

## Recorders
The `recorder_t` class (_rdt_promises/recorder.h_) is a base class for all recorders which implement various output types/formats. We have `trace_recorder_t` (_rdt_promises/trace_recorder.h_) that prints to R console or a file in a human readable form, `sql_recorder_t` that outputs a SQL script for populating a database with data from the trace (or populates that database directly), etc.

All the tracers so far share the implementation of `SEXP` info extraction (it's in the base class).

For each hook, there's a method `hook-name_get_info` (e.g. `function_entry_get_info`) which collects the data from given R structures and gives back a C structure with the info we need.

This structure is subsequently passed into the `hook-name_process` method which actually calls the concrete implementation in one of the derived recorder classes. So far, we only implement pretty-printing or SQL database creation from the collected data, but there are other possible uses. Individual recorders can implement on-the-fly analysis or data filtering, for example.

To avoid runtime cost of virtual calls (for calling the correct tracer implementation based on user configuration passed from R), we implement the recorder hierarchy using CRTP (http://eli.thegreenplace.net/2011/05/17/the-curiously-recurring-template-pattern-in-c).

