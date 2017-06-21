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
}
```

Notice the two lines where methods of `rec` object are called. This is the way we delegate the info extraction (1) and outputting (3) to a `recorder_t` class.

## Recorders
The `recorder_t` class (_rdt_promises/recorder.h_) is a base class for all recorders which implement various output types/formats. We have `trace_recorder_t` (_rdt_promises/trace_recorder.h_) that prints to R console or a file in a human readable form, `sql_recorder_t` that outputs a SQL script for populating a database with data from the trace (or populates that database directly), etc.

All the recorders so far share the implementation of `SEXP` info extraction (it's in the base class).

For each hook, there's a method `hook-name_get_info` (e.g. `function_entry_get_info`) which collects the data from given R structures and gives back a C structure with the info we need.

This structure is subsequently passed into the `hook-name_process` method which actually calls the concrete implementation in one of the derived recorder classes. So far, we only implement pretty-printing or SQL database creation from the collected data, but there are other possible uses. Individual recorders can implement on-the-fly analysis or data filtering, for example.

To avoid runtime cost of virtual calls (for calling the correct recorder implementation based on user configuration passed from R), we implement the recorder hierarchy using CRTP (http://eli.thegreenplace.net/2011/05/17/the-curiously-recurring-template-pattern-in-c).

### Adding a new recorder
If you want to implement a new recorder while reusing the existing interface, you'll need to create a derived class like this:

```C++
class my_recorder_t : public recorder_t<my_recorder_t> {
public:
    void init_recorder();
    void start_trace();
    void finish_trace();
    void function_entry(const call_info_t & info);
    void function_exit(const call_info_t & info);
    void builtin_entry(const call_info_t & info);
    void builtin_exit(const call_info_t & info);
    void force_promise_entry(const prom_info_t & info);
    void force_promise_exit(const prom_info_t & info);
    void promise_created(const prom_id_t & prom_id);
    void promise_lookup(const prom_info_t & info);
    void unwind(const vector<call_id_t> &);
};
```

Each of the declared methods corresponds to a RDT hook or it is used for special purposes like initialization and cleanup (the first three). All of these are exposed in the `recorder_t` interface under the same name but with `_process` appended (they could have the exact same name but that causes a false warning in CLion about shadowing non-virtual methods in derived classes).

So, if you want to call `my_recorder_t::function_entry(...)`, you call `rec.function_entry_process(...)` (as we've seen in the example above).

Note: Due to the way static polymorphism works in C++, all the methods that are part of `recorder_t` interface and call their respective implementations in derived classes via `impl()` (usually defined using the `DELEGATE` macro - see below) must have their counterparts defined even if they're empty. In other words, the fact that `recorder_t::function_entry_process` expects a specific derived implementation forces us to define that implementation in `my_recorder_t` and any other class we would decide to add. At the time of writing this wiki page, the above example contains all the needed methods.

Before you can use your new recorder, you have to register it (in _rdt_promises.cpp_):
```C++
rdt_handler *setup_promises_tracing(SEXP options) {
    tracer_conf_t new_conf = get_config_from_R_options(options);
    tracer_conf.update(new_conf);

    rdt_handler *h = (rdt_handler *) malloc(sizeof(rdt_handler));
    if (tracer_conf.output_format == OutputFormat::TRACE) {
        *h = register_hooks_with<trace_recorder_t>();
    }
    else if (tracer_conf.output_format == OutputFormat::SQL) {
        *h = register_hooks_with<sql_recorder_t>();
    }
    else if (tracer_conf.output_format == OutputFormat::PREPARED_SQL) {
        *h = register_hooks_with<psql_recorder_t>();
    }
    // ADD THIS
    // --------
    else if (tracer_con.output_format == OutputFormat::MY_NEW_FORMAT) {
        *h = register_hooks_with<my_recorder_t>();
    }
    // --------
    else { // TRACE_AND_SQL
        *h = register_hooks_with<compose<trace_recorder_t, sql_recorder_t>>();
    }
    ...
}
```

This of course also requires modifications to `OutputFormat` enum and `get_config_from_R_options` function (_rdt_promises/tracer_conf.cpp_).

### Adding a new method to `recorder_t` interface
If the existing methods aren't sufficient, we can add new ones. There are several options here:
1. A method shared between all recorders (we define it in the base class)
2. A method whose implementation is entirely dependent on the derived recorder (we use the `DELEGATE` macro - see below)
3. A combination of the first two: Part of the implementation is shared, the rest is not (see below)

```C++
template<typename Impl>
class recorder_t {
    ...
public:
    ...
    // 1.
    sometype_t new_method_shared(const SEXP arg1, const SEXP arg2, const int somethingelse) {
        // Do something here
        ...
        return something;
    }

    // 2.
    DELEGATE(new_method_impl_specific, arg_type)
    // Expands to:
    /*
    void new_method_impl_specific_process(const arg_type & info) { \
        impl().new_method_impl_specific(info); \
    }
    */
    DELEGATE(new_method_impl_specific_zero_args) // Expansion analogous
    // Right now, a function generated by this macro can only have zero or one argument.
    // This can be changed though if you play around with the macro definition.

    // 3.
    sometype_t new_method_combo(const SEXP arg1, const SEXP arg2) {
        // Do something here
        ...
        // This is the part where CRTP becomes really useful
        impl().new_method_combo_or_any_other_name(...)
        // Do some more stuff
        ...
        return something;
    }
}
```
In all these cases (except the first one) we of course need to extend all derived classes accordingly (by providing the referenced method's definitions - can be empty as discussed before).

Last but not least, for each new method added into derived recorders, we also need to provide a definition to the `compose_impl` class (_rdt_promises/recorder.h_, details in the next section). That can be done using the `COMPOSE` macro which is used analogously to `DELEGATE`. Continuing with the last example, we would write:

```C++
template<typename ...Rec>
class compose_impl : public recorder_t<compose<Rec...>> {
    ...
public:
    ...
    COMPOSE(new_method_impl_specific, arg_type)
    COMPOSE(new_method_impl_specific_zero_args)
    // Yes we also need this: "combo" method is just a generalization of DELEGATE method
    COMPOSE(new_method_combo_or_any_other_name, ...)
}
```

### The `compose` recorder
The `compose` recorder is a wrapper class that enables us to combine multiple recorder functionalities.

For example, we want to print the human readable trace along with corresponding SQL commands:
```C++
rdt_handler *setup_promises_tracing(SEXP options) {
    ...
    *h = register_hooks_with<compose<trace_recorder_t, sql_recorder_t>>();
    // Instead of just register_hooks_with<trace_recorder_t>(); (or sql_recorder_t)
    ...
}
```

We can pass any number of existing recorders into `compose` class at instantiation. This is possible thanks to C++11's variadic templates.

Upon construction, `compose` creates instances of all the specified recorder classes and stores them inside `std::tuple` (which is a generic heterogeneous list):

```C++
template<typename ...Rec> // Receive any number of types into a parameter pack
class compose : public compose_impl<Rec...> {
public:
    std::tuple<Rec...> rec; // The parameter pack is expanded here (e.g. std::tuple<trace_recorder_t, sql_recorder_t>)
};
```

As you can see, `compose` inherits from `compose_impl`. That is where the interface methods are defined. Basically, what we want for each compose recorder method, is to call all implementations in a sequence. For that purpose, we have the `COMPOSE` macro which generates methods with exactly this behavior.

```C++
template<typename ...Rec>
class compose_impl : public recorder_t<compose<Rec...>> {
    ...
public:
    COMPOSE(function_entry, call_info_t)
    /* Expands to:
    void function_entry(const call_info_t& info) {
        tuple_for_each(this->impl().rec,
                       [&info](auto& r) { r.function_entry(info); });
    }
    where tuple_for_each iterates over tuple elements, passing each into a given lambda function.
    */
    ...
}
```

#### Specializing particular combinations of recorders used in `compose`
You may be wondering why the `compose` recorder is split in two parts (data and methods). Why not just put all of it into one class?

The motivation for this can be demonstrated on the following example.

Suppose we want to generate an SQL script which will also contain human readable trace. In order for the script to be valid, all non-SQL parts have to be commented. We can start by modifying our `trace_recorder_t` class - adding a configuration option for commented output:

```C++
class trace_recorder_t : public recorder_t<trace_recorder_t> {
    bool render_as_sql_comment;
public:
    trace_recorder_t(bool render_as_sql_comment = false) {
        this->render_as_sql_comment = render_as_sql_comment;
    }
    ...
```

Now our constructor takes a `bool` flag but we must provide default value for it. All recorders must share the exact same interface and that includes the need for constructor which can be invoked without any arguments (`compose` recorder relies on this when it initializes the `rec` tuple).

What we really want here is a way to override the default `compose` recorder behavior for a particular combination of parameters (`<trace_recorder_t, sql_recorder_t`> in this case) and that's where template specialization comes in:

```C++
template<>
class compose<trace_recorder_t, sql_recorder_t> : public compose_impl<trace_recorder_t, sql_recorder_t> {
public:
    std::tuple<trace_recorder_t, sql_recorder_t> rec;
    // Here we override the parameter-less construction
    // and pass the correct value into trace_recorder_t constructor
    compose() : rec(trace_recorder_t(true), sql_recorder_t()) {}
}
// For compose<sql_recorder_t, trace_recorder_t> we would have to repeat this because the parameter list is ordered.
// Macros can help us (see SQL_COMPOSE in rdt_promises/trace_recorder.h).
```

This tells the compiler that whenever someone instantiates `compose` with these two recorders, an alternative class definition will be used instead of the generic one. C++ only lets us override the whole class at once though. That's why all the methods have been moved to `compose_impl` which remains unchanged.