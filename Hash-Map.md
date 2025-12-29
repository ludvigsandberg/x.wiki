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
Hash maps require hashing algorithms and they vary between types, 
it's up to the user to create and provide these algorithms

Example
```c
#include <x/map.h>
#include <stdint.h>
#include <string.h>
#include <stdbool.h>

uint64_t hash(const char **key) {
    uint64_t hash = 14695981039346656037ul;

    for (size_t i = 0; i < strlen(*key); ++i) {
        hash ^= (uint64_t)(uint8_t)(*key)[i];
        hash *= 1099511628211ul;
    }

    return hash;
}

bool eq(const char **a, const char **b) {
    return strlen(*a) == strlen(*b) && memcmp(*a, *b, strlen(*a)) == 0;
}

int main() {
    xmap(char *, int) m;
    xmap_new(m);
    
    char *key = "hello";
    int val = 123;
    
    xmap_set(m, hash, eq, key, val);
}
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
    // dereference key and val to access their data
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