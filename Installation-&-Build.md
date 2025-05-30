# Installation & Build

This page describes how to build, install, and uninstall the `lists` library.

---

## Prerequisites

- A C compiler supporting C89/C90 or GNU extensions (e.g., `gcc`)
- `make` build tool
- POSIX threads library (`pthread`) (usually included in standard Linux distributions)

---

## Build

To build the static library `liblists.a` from source, run:

```sh
make
```

This compiles the source files and creates the `liblists.a` archive in the project root.

---

## Clean Build Artifacts

To remove object files and the library binary, run:

```sh
make clean
```

---

## Installation

By default, the library installs into `/usr/local`:

```sh
sudo make install
```

This will copy the static library to:

```
/usr/local/lib/liblists.a
```

and the public header to:

```
/usr/local/include/lists.h
```

---

## Custom Installation Prefix

To install the library to a custom location (e.g., `/opt/mylibs`), specify the `PREFIX` variable:

```sh
sudo make install PREFIX=/opt/mylibs
```

The files will be installed to:

- `/opt/mylibs/lib/liblists.a`
- `/opt/mylibs/include/lists.h`

Make sure to adjust your compiler and linker flags accordingly to find headers and libraries in this custom path.

---

## Uninstallation

To remove installed files, run:

```sh
sudo make uninstall
```

or with a custom prefix:

```sh
sudo make uninstall PREFIX=/opt/mylibs
```

This deletes the installed library and header from the respective directories.

---

## Notes

- The library is built as a static archive (`.a` file).  
- No shared library or pkg-config files are provided.  
- The library depends on POSIX threads only when constructed with thread safety enabled.
