# Examples

This section demonstrates typical usage patterns of the `lists` library.

---

## Creating and Destroying a List

``c
list_t *my_list = list_construct(1); // Create a thread-safe list
if (!my_list) {
    perror("Failed to create list");
    exit(1);
}

// Destruct the list and free resources
list_destruct(my_list, free); // Provide destructor if elements were dynamically allocated
```

---

## Adding and Removing Elements

``c
int *value = malloc(sizeof(int));
*value = 42;
list_add(my_list, value);   // Add to end
list_push(my_list, value);  // Add to head

void *removed = list_remove(my_list); // Removes from head (FIFO)
free(removed);
```

---

## Peeking at the First Element

``c
list_lock(my_list);
void *first = list_peek(my_list);
list_unlock(my_list);
```

---

## Waiting for Data (in multithreaded context)

``c
void *thread_func(void *arg) {
    list_t *l = (list_t *)arg;
    list_wait(l); // Blocks until list is non-empty

    list_lock(l);
    void *data = list_remove(l);
    list_unlock(l);

    // Process data...
    return NULL;
}
```

---

## Iterating over Elements

Non-thread-safe (or pre-locked) usage:
``c
list_foreach(my_list) {
    printf("Element: %p\n", node->value);
}
```

Thread-safe iteration:
``c
list_foreach_lock(my_list) {
    printf("Element: %p\n", node->value);
} list_foreach_unlock;
```

---

## Custom Cleanup with Destructor

``c
void my_destructor(void *ptr) {
    free(ptr);
}

list_clear(my_list, my_destructor);
```

---

## Using with Custom Structs

``c
typedef struct {
    int id;
    char name[32];
} item_t;

item_t *item = malloc(sizeof(item_t));
item->id = 1;
strcpy(item->name, "Test");

list_add(my_list, item);
```