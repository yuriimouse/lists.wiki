Integrating the `lists` library into your C project is simple and flexible. You can link against the compiled static library or include the source directly for minimal setups.

---

## Static Library

After building and installing:
```sh
sudo make install PREFIX=/your/prefix
```

You can compile your application with:
```sh
gcc your_app.c -L/your/prefix/lib -llists -I/your/prefix/include
```

Make sure to:
 - Link against `-llists`
 - Add the `include/` directory to your compiler’s search path

## Source Inclusion (Embedded)

Alternatively, you can include the source directly in small or embedded projects.

Steps:
1. Copy lists.h and lists.c into your project.
2. Add them to your build system (e.g., Makefile, CMakeLists.txt, etc.)
3. Include as usual:
```c
#include "lists.h"
```

This approach avoids external dependencies and build steps.

## Threading Dependencies

If you use thread-safe lists (is_safe = 1), your project must link against pthread:
```sh
gcc your_app.c -llists -lpthread
```
Or if embedding:
```sh
gcc your_app.c lists.c -lpthread
```

## Header Usage

All public functions are declared in lists.h. Include it in every source file that interacts with the list:
```c
#include <lists.h> // if installed system-wide
// or
#include "lists.h" // if embedded locally
```

## Example with Custom Path
```sh
gcc main.c -I./mylib/include -L./mylib/lib -llists
```

Set the environment variable `LD_LIBRARY_PATH` if needed:
```sh
export LD_LIBRARY_PATH=./mylib/lib:$LD_LIBRARY_PATH
```

## Summary
| Integration Method | Suitable For              | Requires pthread   |
| ------------------ | ------------------------- | ------------------ |
| Static Linking     | Most use cases            | Yes (if `is_safe`) |
| Source Inclusion   | Embedded / minimal builds | Yes (if `is_safe`) |
