# trainwreck_string 

### Summary
```cpp
struct trainwreck_string {
  const uint8_t *data;
  size_t len;
};
```

### Fields
* `data`: This is a pointer to the data of the string itself. This should almost always be encoded as utf-8, and failure to do so will yield an error, unless noted otherwise.
* `len`: This is the length, in bytes, of the data pointed to by the `data` pointer. Note that this means users are not required to null terminate strings before passing them to the api.

# trainwreck_decoder_callback_args 

### Definitions
* Version 1
```cpp
struct trainwreck_decoder_callback_args {
  uint32_t version;
  void *user_context;
  void *log_context;
  const void *object;
};
```

### Fields
* `version`: This fields indicates the api version of the struct itself and therefore which fields are valid for usage. See above for which fields are available in which version.
* `user_context`: This is the context pointer provided when calling the `trainwreck_register_decoder` function.
* `log_context`: This is the log context pointer required for making calls to the family of `trainwreck_log_*` functions.
* `object`: This is an instance of the polymorphic object after it has been adjusted to account for displacements in the inheritance hierarchy. The user may simply `reinterpret_cast` it to whatever type they registered for.

# trainwreck_section_callback_args

### Definitions
* Version 1
```cpp
struct trainwreck_section_callback_args {
  uint32_t version;
  void *user_context;
  void *log_context;
  const EXCEPTION_POINTERS *exception;
};
```

### Fields
* `version`: This fields indicates the api version of the struct itself and therefore which fields are valid for usage. See above for which fields are available in which version.
* `user_context`: This is the context pointer provided when calling the `trainwreck_register_section` function.
* `log_context`: This is the log context pointer required for making calls to the family of `trainwreck_log_*` functions.
* `exception`: This is the exception which triggered the crash log to run.