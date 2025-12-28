# Array
Generic, dynamic array

## Header
```c
#include <x/arr.h>
```

## Create
```c
xarr(int) a;
```
```c
typedef xarr(int) int_arr_t;

int_arr_t a;
```

## Init
```c
xarr_new(a);
```
```c
xarr_new_n(a, 10);
```
```c
xarr_new_n_zero(a, 10);
```
```c
xarr_new_reserve(a, 10);
```
```c
xarr_new_reserve_zero(a, 10);
```

## Free
```c
xarr_free(a);
```

## Length
```c
xalen(a); // size_t
```

## Capacity
```c
xacap(a); // size_t
```

## Resize
```c
xarr_resize(a, 20);
```

## Insert
```c
size_t idx = 5;
int elem = 123;

xarr_insert(a, idx, elem);
```
```c
size_t idx = 5;
int elems[] = {1, 2, 3};

xarr_insert_n(a, idx, 3, elems);
```

## Append
```c
int elem = 123;

xarr_append(a, elem);
```
```c
int elems[] = {1, 2, 3};

xarr_append_n(a, 3, elems);
```

## Remove
```c
size_t idx = 5;

xarr_remove(a, idx);
```
```c
size_t idx = 5;

xarr_remove_n(a, idx, 3);
```
```c
int *ptr = &a[5];

xarr_remove_ptr(a, ptr);
```