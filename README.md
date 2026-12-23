# Ghoti.io Defiant Storage Memory

Keeps [Defiant Storage](https://github.com/Ghoti-io/defiant-storage) data in memory.
There is nothing to set up and nothing to clean up, which makes it a good fit for
tests and for trying things out. Everything is gone when the program ends.

It is written in C17, works from C++, and is part of the
[Ghoti.io suite](https://github.com/Ghoti-io/suite).

> **Early development.** Do not use Defiant for anything real yet. Its API and
> the way it stores data can still change.

## A first look

This program, `visits.c`, counts visits to one site:

```c
#include <ghoti.io/defiant-storage-memory/defiant-storage-memory.h>
#include <ghoti.io/defiant-storage/defiant-storage.h>
#include <stdio.h>

int main(void) {
  GDEFSTOR_Store * store = NULL;
  if (gdefsmemory_store_create(NULL, NULL, &store) != GDEFSMEMORY_OK) {
    return 1;
  }

  // Count two visits to one site, in one write.
  GDEFSTOR_Write * write = NULL;
  uint64_t visits = 0;
  if (gdefstor_write_begin(store, "site-a", 6, NULL, &write) == GDEFSTOR_OK) {
    gdefstor_counter_next(write, "visits", 6, &visits);
    gdefstor_counter_next(write, "visits", 6, &visits);
    if (gdefstor_write_commit(write) != GDEFSTOR_OK) {
      gdefstor_store_destroy(store);
      return 1;
    }
  }

  // Another site has a counter of its own.
  uint64_t other = 0;
  gdefstor_counter_peek(store, "site-a", 6, "visits", 6, &visits);
  gdefstor_counter_peek(store, "site-b", 6, "visits", 6, &other);
  printf("site-a: %d, site-b: %d\n", (int)visits, (int)other);

  gdefstor_store_destroy(store);
  return 0;
}
```

It prints `site-a: 2, site-b: 0`.

## How the Defiant libraries fit together

Defiant is a self-hosted framework: software for building websites and
applications that you run on your own server. It looks after accounts,
permissions, content with its full history, page templates and add-on modules.
One installation can hold several separate sites, and keeps their data apart. The
web is its first front end.

It is split into libraries, each building on the ones below it:

| If you want to... | Start with |
| --- | --- |
| Run a Defiant site, or see what it does | [Defiant Web](https://github.com/Ghoti-io/defiant-web) |
| Work with accounts, permissions, content and templates from C | [Defiant Core](https://github.com/Ghoti-io/defiant-core) |
| Store content with its history, without the rest of the framework | [Defiant Storage](https://github.com/Ghoti-io/defiant-storage), plus one of the next three |
| ...in memory, for tests | [Defiant Storage Memory](https://github.com/Ghoti-io/defiant-storage-memory) |
| ...in SQLite files | [Defiant Storage SQLite](https://github.com/Ghoti-io/defiant-storage-sqlite) |
| ...in PostgreSQL | [Defiant Storage Postgres](https://github.com/Ghoti-io/defiant-storage-postgres) |
| Add support for another SQL database | [Defiant Storage SQL](https://github.com/Ghoti-io/defiant-storage-sql) |
| Check that a page does not reveal internal ids | [Defiant Test](https://github.com/Ghoti-io/defiant-test) |

[Vendor SQLite](https://github.com/Ghoti-io/vendor-sqlite) is SQLite itself, packaged to build with the
rest. If you are new here, start with Defiant Web.

## Get it

Defiant Storage Memory comes with the Ghoti.io suite. Follow the
[suite's instructions](https://github.com/Ghoti-io/suite) to build and install
the libraries, then compile your program with:

```bash
cc -o visits visits.c $(pkg-config --cflags --libs ghoti.io-defiant-storage-memory-0)
```

The suite's "Use a library in your program" section covers the setup this
command needs.

## What's in the box

Two functions, both in [`memory.h`](include/ghoti.io/defiant-storage-memory/memory.h):

| I want to... | Function |
| --- | --- |
| Open a store for content | `gdefsmemory_store_create()` |
| Open a store for encryption keys | `gdefsmemory_keystore_create()` |

Everything after that is
[Defiant Storage](https://github.com/Ghoti-io/defiant-storage): use its functions to
read and write.

## Good to know

- **Close a store with `gdefstor_store_destroy()`**, and a key store with
  `gdefstor_keystore_destroy()`. Both come from Defiant Storage.
- **`NULL` means the defaults** for the allocator and the limits.
- **Queries look at every entry of the type.** That is fine for tests and slow for
  a lot of data.
- **The key store is for tests only.** You give it the functions that encrypt and
  decrypt, and it loses the keys when the program ends.

## Platforms and status

Defiant Storage Memory has not had its first release, so its API can still change.
It supports everything in the Defiant Storage interface.

| Platform | State |
| --- | --- |
| Linux | The main platform |
| Windows | Cross-built with MinGW and tested under Wine, not on Windows itself |
| macOS | Not tested |

## Working on Defiant Storage Memory

It needs only [Defiant Storage](https://github.com/Ghoti-io/defiant-storage), whose
shared tests it runs. The suite installs it for you. The
tests also need [GoogleTest](https://github.com/google/googletest).

From the directory that holds `suite/` and `libs/`, after a local install:

```bash
export PKG_CONFIG_PATH="$PWD/.local/share/pkgconfig"
make -C libs/defiant-storage-memory test PREFIX="$PWD/.local"
```

| Command | What it does |
| --- | --- |
| `make test` | Runs the tests and the other checks |
| `make test-asan` | Runs the tests with memory and undefined-behavior checks |
| `make test-valgrind` | Runs the tests under Valgrind (Linux only) |
| `make docs` | Builds the reference manual |

## License

LGPL-3.0-only. See [COPYING.LESSER](COPYING.LESSER), and [COPYING](COPYING) for
the GPL text it builds on.

Contributions are not being accepted at this time.
[CONTRIBUTING.md](CONTRIBUTING.md) says what helps instead.
