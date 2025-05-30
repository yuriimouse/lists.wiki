
# Thread Safety

The `lists` library supports optional thread safety for multi-threaded environments. This is controlled by the `is_safe` flag passed during list creation.

---

## Enabling Thread Safety

To enable thread safety, create a list with the `is_safe` parameter set to a non-zero value:

```c
list_t *mylist = list_construct(1); // Thread-safe list
```

Internally, the library uses a `pthread_mutex_t` and `pthread_cond_t` to protect access and implement condition-based waiting.

---

## Locking and Unlocking

Use the `list_lock()` and `list_unlock()` macros to perform atomic operations if you directly interact with list contents:

```c
list_lock(mylist);
// Safe read or modification of list
list_unlock(mylist);
```

For example:

```c
list_lock(mylist);
void *item = list_get(mylist);
process(item);
list_unlock(mylist);
```

---

## Waiting on Empty Lists

If a list is thread-safe, you can wait for items using:

```c
list_wait(mylist);
```

This function blocks the current thread until the list is non-empty.

---

## Foreach With Locks

The library provides safe iteration macros:

```c
list_foreach_lock(mylist)
{
    printf("item = %p\n", node->value);
}
list_foreach_unlock;
```

These macros handle locking/unlocking around a `for` loop.

---

## Important Notes

- Thread safety is **opt-in** and must be explicitly requested.
- Use `list_lock()`/`list_unlock()` around multiple actions if atomicity is required.
- `list_wait()` is only valid on safe lists.

---

## Summary

Thread safety in `lists` is designed to be minimal but sufficient for producer-consumer scenarios and safe multi-threaded access. It's disabled by default for performance.
