# Queue
Generic, dynamic queue

Note: very simple, not memory efficient

## Header
```c
#include <x/queue.h>
```

## Create
```c
xqueue(int) q;
```
```c
typedef xqueue(int) int_queue_t;

int_queue_t q;
```

## Init
```c
xqueue_new(q, 10); // capacity = 10
```

## Free
```c
xqueue_free(q);
```

## Length
```c
xqueue_len(q); // size_t
```

## Push
```c
int elem = 123;

xqueue_push(q, elem);
```

## Pop
```c
int elem = xqueue_pop(q);
```