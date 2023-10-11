## Summary
```cpp
struct trainwreck_string {
  const uint8_t *data;
  size_t len;
};
```

## Fields
* `data`: This is a pointer to the data of the string itself. This should almost always be encoded utf-8, and failure to do so will yield an error, unless noted otherwise.
* `len`: This is the length, in bytes, of the data pointed to by the `data` pointer. Note that this means users are not required to null terminate strings before passing them to the api.