# trainwreck_log_indent

### Summary
```cpp
enum trainwreck_error trainwreck_log_indent(void *context);
```

### Parameters
* `context`: The context pointer for the log itself. This is typically given as `log_context` in callback arguments.

### Remarks
Adds one indentation level to the log. Be sure to pair this with a call to `trainwreck_log_dedent` to restore the indentation state.

# trainwreck_log_dedent

### Summary
```cpp
enum trainwreck_error trainwreck_log_dedent(void *context);
```

### Parameters
* `context`: The context pointer for the log itself. This is typically given as `log_context` in callback arguments.

### Remarks
Removes one indentation level from the log.

# trainwreck_log_write_line

### Summary
```cpp
enum trainwreck_error trainwreck_log_write_line(
    void *context, const struct trainwreck_string *line);
```

### Parameters
* `context`: The context pointer for the log itself. This is typically given as `log_context` in callback arguments.
* `line`: The line the user wishes to write to the log. This should be a complete line, as a newline will be written after the provided input. This parameter is expected to be valid utf-8.

### Remarks
Writes a complete line to the log.

# trainwreck_register_section

### Summary
```cpp
enum trainwreck_error trainwreck_register_section(
    uint32_t register_where, uint32_t register_how,
    const struct trainwreck_string *header,
    trainwreck_register_section_callback_t callback, void *user_context);
```

### Parameters
* `register_where`: An option from `trainwreck_section_where`. This indicates which pre-packaged section the new section will be inserted relative to.
* `register_how`: An option from `trainwreck_section_how`. This indicates how the new section will be inserted, either before or after the pre-packaged one.
* `header`: This is the header of the custom section. For example, `TRAINWRECK_SECTION_SYSTEM_SPECS` uses a header of `"SYSTEM SPECS"`. This parameter is expected to be valid utf-8.
* `callback`: This method will be invoked when the custom section is ready to print. Users need not indent the section, as it is done for them.
* `user_context`: Any context the user would like to be supplied to the callback, or `NULL` if they do not need it.

# trainwreck_register_decoder

### Summary
```cpp
enum trainwreck_error trainwreck_register_decoder(
    const struct trainwreck_string *decorated_name,
    trainwreck_register_decoder_callback_t callback, void *user_context);
```

### Parameters
* `decorated_name`: The decorated name of the type the user wishes to decode. For example: `".?AVTESForm@@"` would register a decoder for the type `TESForm`. This parameter does _not_ need to be valid utf-8, it only needs to match the type name embedded in the image file.
* `callback`: This method will be invoked when an instance of the given type is encountered. Users do not need to adjust the given object to account for offsets within the class hierarchy, as it will be done automatically for them.
* `user_context`: Any context the user would like to be supplied to the callback, or `NULL` if they do not need it.