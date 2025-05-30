The `lists` library uses standard C conventions for error handling, primarily through `errno`. This allows calling code to detect and respond to common error conditions.

---

## General Rules

Each function in the API sets `errno` to one of the standard error codes on failure. On success, `errno` is cleared (`errno = 0`).

### Common `errno` Values:

| Error Code | Meaning | Typical Causes |
|------------|---------|----------------|
| `EINVAL`   | Invalid argument | NULL list pointer, improper usage |
| `ENOMEM`   | Out of memory    | Allocation failure during add/push |
| `ENODATA`  | No data available | Trying to remove or get from an empty list |

---

## Example

```c
#include <lists.h>
#include <errno.h>
#include <stdio.h>

int main() {
    list_t *list = list_construct(0);
    void *data = list_remove(list); // will fail on empty list

    if (!data && errno == ENODATA) {
        printf("List is empty\n");
    }

    list_destruct(list, NULL);
    return 0;
}
```

## Guidelines for Safe Use
 - Always check return values of list_* functions.
 - Use errno only after a function returns an error.
 - Do not rely on errno if the function succeeds.
 - Multithreaded code should handle errors per-thread, avoiding global assumptions.

## Notes
 - list_wait() does not set errno.
 - list_foreach macros do not interact with errno.