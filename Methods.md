# `trainwreck_log_indent`

### Summary
```cpp
enum trainwreck_error __cdecl trainwreck_log_indent(void *context);
```

### Parameters
* `context`: The context pointer for the log itself. This is typically given as `log_context` in callback arguments.

### Thread Safety
This method is _not_ safe to call concurrently from multiple threads.

### Remarks
Adds one indentation level to the log. Be sure to pair this with a call to [`trainwreck_log_dedent`](https://github.com/Ryan-rsm-McKenzie/trainwreck-api/wiki/Methods#trainwreck_log_dedent) to restore the indentation state.

# `trainwreck_log_dedent`

### Summary
```cpp
enum trainwreck_error __cdecl trainwreck_log_dedent(void *context);
```

### Parameters
* `context`: The context pointer for the log itself. This is typically given as `log_context` in callback arguments.

### Thread Safety
This method is _not_ safe to call concurrently from multiple threads.

### Remarks
Removes one indentation level from the log.

# `trainwreck_log_write_line`

### Summary
```cpp
enum trainwreck_error __cdecl trainwreck_log_write_line(
    void *context, const struct trainwreck_string *line);
```

### Parameters
* `context`: The context pointer for the log itself. This is typically given as `log_context` in callback arguments.
* `line`: The line the user wishes to write to the log. This should be a complete line, as a newline will be written after the provided input. This parameter is expected to be valid utf-8.

### Thread Safety
This method is _not_ safe to call concurrently from multiple threads.

### Remarks
Writes a complete line to the log.

# `trainwreck_register_section`

### Summary
```cpp
enum trainwreck_error __cdecl trainwreck_register_section(
    uint32_t register_where, uint32_t register_how,
    const struct trainwreck_string *header,
    trainwreck_register_section_callback_t callback, void *user_context);
```

### Parameters
* `register_where`: An option from [`trainwreck_section_where`](https://github.com/Ryan-rsm-McKenzie/trainwreck-api/wiki/Types#trainwreck_section_where). This indicates which pre-packaged section the new section will be inserted relative to.
* `register_how`: An option from [`trainwreck_section_how`](https://github.com/Ryan-rsm-McKenzie/trainwreck-api/wiki/Types#trainwreck_section_how). This indicates how the new section will be inserted, either before or after the pre-packaged one.
* `header`: This is the header of the custom section. For example, [`TRAINWRECK_SECTION_SYSTEM_SPECS`](https://github.com/Ryan-rsm-McKenzie/trainwreck-api/wiki/Types#trainwreck_section_where) uses a header of `"SYSTEM SPECS"`. This parameter is expected to be valid utf-8.
* `callback`: This method will be invoked when the custom section is ready to print. Users need not indent the section, as it is done for them.
* `user_context`: Any context the user would like to be supplied to the callback, or `NULL` if they do not need it.

### Thread Safety
This method is safe to call concurrently from multiple threads as many times as needed.

### Examples
* C
```cpp
#include <trainwreck.h>
#include <string.h>

#define TRAINWRECK_STRING(string) \
    { .data = (const uint8_t *)string, .len = strlen(string), }

void __cdecl section_callback(
    const struct trainwreck_section_callback_args *args) {
    const struct trainwreck_string question =
        TRAINWRECK_STRING("Why did the chicken cross the road?");
    trainwreck_log_write_line(args->log_context, &question);

    const struct trainwreck_string response =
        TRAINWRECK_STRING("To get to the other side!");
    trainwreck_log_indent(args->log_context);
    trainwreck_log_write_line(args->log_context, &response);
    trainwreck_log_dedent(args->log_context);
}

void register_section() {
    const struct trainwreck_string header = TRAINWRECK_STRING("MY SECTION");
    trainwreck_register_section(TRAINWRECK_SECTION_SYSTEM_SPECS,
                                TRAINWRECK_SECTION_BEFORE, &header,
                                &section_callback, NULL);
}
```
* C++
```cpp
#include <trainwreck.h>

void register_section() {
    trainwreck::register_section(
        TRAINWRECK_SECTION_SYSTEM_SPECS, TRAINWRECK_SECTION_BEFORE,
        "MY SECTION", [](auto args) {
            auto log = trainwreck::Log(args->log_context);
            log.write_line("Why did the chicken cross the road?");
            log.with_indent([](auto &&log) {
                log.write_line("To get to the other side!");
            });
        });
}
```

# `trainwreck_register_decoder`

### Summary
```cpp
enum trainwreck_error __cdecl trainwreck_register_decoder(
    const struct trainwreck_string *decorated_name,
    trainwreck_register_decoder_callback_t callback, void *user_context);
```

### Parameters
* `decorated_name`: The decorated name of the type the user wishes to decode. For example: `".?AVTESForm@@"` would register a decoder for the type `TESForm`. This parameter does _not_ need to be valid utf-8, it only needs to match the type name embedded in the image file.
* `callback`: This method will be invoked when an instance of the given type is encountered. Users do not need to adjust the given object to account for offsets within the class hierarchy, as it will be done automatically for them.
* `user_context`: Any context the user would like to be supplied to the callback, or `NULL` if they do not need it.

### Thread Safety
This method is safe to call concurrently from multiple threads as many times as needed.

### Remarks
Users should be careful that the object they receive may not actually constitute a valid object of the type they registered for. The memory may just happen to sit next to a dead instance of a pointer to the registered object's vtable, or it is possible that the object itself is corrupted (and therefore triggered the crash). As such, users should wrap any code inside SEH (`__try`/`__except`) to catch any errors from dereferencing bad pointers.

### Examples
* C
```cpp
#include <trainwreck.h>
#include <stdio.h>
#include <string.h>

#define TRAINWRECK_STRING(string) \
    { .data = (const uint8_t *)string, .len = strlen(string), }

struct TESForm {
    char padding[0x30];
    uint32_t formID;
};

void __cdecl decoder_callback(
    const struct trainwreck_decoder_callback_args *args) {
    const struct TESForm *form = (const struct TESForm *)args->object;
    char buffer[0x100] = {0};
    __try {
        snprintf(buffer, sizeof(buffer), "FormID: %X", form->formID);
    } __except (EXCEPTION_EXECUTE_HANDLER) {
        strncpy(buffer, "FormID: <INVALID>", sizeof(buffer));
    }
    const struct trainwreck_string line = TRAINWRECK_STRING(buffer);
    trainwreck_log_write_line(args->log_context, &line);
}

void register_decoder() {
    const struct trainwreck_string decorated_name =
        TRAINWRECK_STRING(".?AVTESForm@@");
    trainwreck_register_decoder(&decorated_name, &decoder_callback, NULL);
}
```
* C++
```cpp
#include <trainwreck.h>
#include <cstdint>
#include <format>

struct TESForm {
    char padding[0x30];
    std::uint32_t formID;
};

void register_decoder() {
    trainwreck::register_decoder(".?AVTESForm@@", [](auto args) {
        auto log = trainwreck::Log(args->log_context);
        const auto form = reinterpret_cast<const TESForm *>(args->object);
        try {
            log.write_line(std::format("FormID: {:X}", form->formID));
        } catch (...) {
            // requires compiling with /EHa
            log.write_line("FormID: <INVALID>");
        }
    });
}
```