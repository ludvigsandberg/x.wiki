# Hash Map
Generic hash map

## Header
```c
#include <x/map.h>
```

## Create
```c
xmap(char *, int) m;
```
```c
typedef xmap(char *, int) str_to_int_map_t;

str_to_int_map_t m;
```

## Hashing
### Strings
The `<x/string.h>` header has built in hashing and equality functions for `xarr(char)` strings and null terminated `char *` strings

Example
```c
#include <x/map.h>
#include <x/arr.h>
#include <x/string.h>

// xarr(char) string

xmap(xarr(char), int) m;
xmap_new(m);

xarr(char) key;
xarr_from_string_literal(key, "hello", 5);

int val = 123;

xmap_set(m, xstring_hash, xstring_eq, key, val);

// null terminated string

xmap(char *, int) m;
xmap_new(m);

char *key = "hello";
int val = 123;

xmap_set(m, xstring_hash_nt, xstring_eq_nt, key, val);
```

### Custom Types
For other types of keys you should create your own hashing and equality functions

Example
```c
#include <x/map.h>

uint64_t hash(const int *key) {
    return (uint64_t)*key;
}

bool eq(const int *a, const int *b) {
    return *a == *b;
}

xmap(int, int) m;
xmap_new(m);

xmap_set(m, hash, eq, (int){123}, (int){456});
```

## Init
```c
xmap_new(m);
```
```c
xmap_new_reserve(m, 1024);
```

## Free
```c
xmap_free(m);
```

## Iterate
```c
char **key;
int *val;

xmap_foreach(m, key, val) {
    // deref key and val to access their data
    // key is read only
}
```

## Get
Key must exist
```c
char *key = "hello";
int *val;

xmap_get(m, hash, eq, key, val);
```
Key may not exist
```c
char *key = "hello";
int *val;

xmap_get_maybe_null(m, hash, eq, key, val); // val may be NULL
```

## Contains
```c
char *key = "hello";
bool exists;

xmap_contains(m, hash, eq, key, exists);
```

## Set
```c
char *key = "hello";
int val = 123;

xmap_set(m, hash, eq, key, val);
```

## Remove
```c
char *key = "hello";

xmap_remove(m, hash, eq, key);
```