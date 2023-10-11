# trainwreck_decoder_callback_args 
## Definitions

### Version 1
```cpp
struct trainwreck_decoder_callback_args {
  uint32_t version;
  void *user_context;
  void *log_context;
  const void *object;
};
```

## Fields
* `version`: This fields indicates the api version of the struct itself and therefore which fields are valid for usage. See above for which fields are available in which version.
* `user_context`: This is the context pointer the user provided when calling the `trainwreck_register_decoder` function.
* `log_context`: This is the log context pointer required for making calls to the family of `trainwreck_log_*` functions.
* `object`: This is an instance of the polymorphic object after it has been adjusted to account for displacements in the inheritance hierarchy. The user may simply `reinterpret_cast` it to whatever type they registered for.