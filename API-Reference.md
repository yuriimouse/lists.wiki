# Usage

## Including the Library

Include the header file in your C source code:

```c
#include <lists.h>
```

Make sure the compiler can find the header by specifying the include path if installed in a custom location, for example:
```sh
gcc -Isome/custom/path/include yourfile.c -Lsome/custom/path/lib -llists
```

## Linking

Link your program with the static library liblists.a:
```sh
gcc yourfile.c -L/usr/local/lib -llists
```

Adjust the library path (-L) if installed to a custom prefix.

## Coding

### Creating a List

To create a new list, use `list_construct` with a flag indicating if the list should be *thread-safe*:
```c
// Create a non-thread-safe list
list_t *mylist = list_construct(0);

// Create a thread-safe list
list_t *safe_list = list_construct(1);
```

### Adding and Removing Elements

Add elements to the end (queue behavior):
```c
list_add(mylist, pointer_to_data);
```

Push elements to the front (stack behavior):
```c
list_push(mylist, pointer_to_data);
```

Remove and return element from the front:
```c
void *data = list_remove(mylist);
```

### Accessing Elements

Get the value at the head without removing:
```c
void *data = list_get(mylist);
```

### Thread-safe lists

Wait until the list has at least one element:
```c
list_wait(safe_list);
```

Locking and Unlocking for safe lists, to perform atomic operations on the list data:
```c
list_lock(safe_list);
// ... access or modify list ...
list_unlock(safe_list);
```

### Iterating Over the List

Using macros for simple iteration:
```c
list_foreach(mylist) {
    void *val = node->value;
    // process val
}
```

For thread-safe lists with locking:
```c
list_foreach_lock(safe_list) {
    void *val = node->value;
    // process val
}
list_foreach_unlock;
```