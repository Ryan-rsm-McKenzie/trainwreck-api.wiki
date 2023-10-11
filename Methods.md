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
* `header`: This is the header of the custom section. For example, `TRAINWRECK_SECTION_SYSTEM_SPECS` uses a header of `"SYSTEM SPECS"`.
* `callback`: This method will be invoked when the custom section is ready to print. Users need not indent the section, as it is done for them.
* `user_context`: Any context the user would like to be supplied to the callback, or `NULL` if they do not need it.