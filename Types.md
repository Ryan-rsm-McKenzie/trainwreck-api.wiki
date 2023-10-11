# `trainwreck_string`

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

# `trainwreck_decoder_callback_args`

### Summary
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
* `user_context`: This is the context pointer provided when calling the [`trainwreck_register_decoder`](https://github.com/Ryan-rsm-McKenzie/trainwreck-api/wiki/Methods#trainwreck_register_decoder) method.
* `log_context`: This is the log context pointer required for making calls to the family of `trainwreck_log_*` methods.
* `object`: This is an instance of the polymorphic object after it has been adjusted to account for displacements in the inheritance hierarchy. The user may simply `reinterpret_cast` it to whatever type they registered for.

# `trainwreck_section_callback_args`

### Summary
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
* `user_context`: This is the context pointer provided when calling the [`trainwreck_register_section`](https://github.com/Ryan-rsm-McKenzie/trainwreck-api/wiki/Methods#trainwreck_register_section) method.
* `log_context`: This is the log context pointer required for making calls to the family of `trainwreck_log_*` methods.
* `exception`: This is the exception which triggered the crash logger to run.

# `trainwreck_error`

### Summary
```c
enum trainwreck_error {
  TRAINWRECK_ERROR_OK = 0,

  TRAINWRECK_ERROR_REGISTER_SECTION_WHERE_INVALID,
  TRAINWRECK_ERROR_REGISTER_SECTION_HOW_INVALID,
  TRAINWRECK_ERROR_REGISTER_SECTION_HEADER_INVALID,
  TRAINWRECK_ERROR_REGISTER_SECTION_CALLBACK_INVALID,

  TRAINWRECK_ERROR_LOG_CONTEXT_INVALID,
  TRAINWRECK_ERROR_LOG_LINE_INVALID,

  TRAINWRECK_ERROR_REGISTER_DECODER_DECORATED_NAME_INVALID,
  TRAINWRECK_ERROR_REGISTER_DECODER_CALLBACK_INVALID,
};
```

### Remarks
`trainwreck_error` is a container for all errors which the user can expect to be returned from the api. `TRAINWRECK_ERROR_OK` indicates the method itself was successful, otherwise one of the error codes will be returned, grouped by the method(s) which yield them, and generally self explanatory as to what they mean.

# `trainwreck_section_where`

### Summary
```c
enum trainwreck_section_where {
  TRAINWRECK_SECTION_SYSTEM_SPECS = 0,
  TRAINWRECK_SECTION_CALL_STACK,
  TRAINWRECK_SECTION_REGISTERS,
  TRAINWRECK_SECTION_STACK,
  TRAINWRECK_SECTION_MODULES,
  TRAINWRECK_SECTION_XSE_PLUGINS,
};
```

### Remarks
Users must pass one of these options to indicate where they want to register their custom section in the log. All sections that come pre-packaged with trainwreck will be listed in this enum.

# `trainwreck_section_how`

### Summary
```c
enum trainwreck_section_how {
  TRAINWRECK_SECTION_BEFORE = 0,
  TRAINWRECK_SECTION_AFTER,
};
```

### Remarks
Users must pass one of these options to indicate where they would like to insert their custom section relative to the indicated [`trainwreck_section_where`](https://github.com/Ryan-rsm-McKenzie/trainwreck-api/wiki/Types#trainwreck_section_where), either before or after the section itself.