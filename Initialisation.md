`t_array` is a typdef of `void **`. A `t_array` should always be initialised.

# Functions
```c
int
ar_init(t_array *array, size_t size);
```
### Description
Init **array** with custom **size**. If **size** is equal to 0 or 1, **array** is empty with a size of 1.

### Returns
Return 1 if **array** have been initialised properly. Else 0.

------
```c
int
ar_init_values(t_array *array, size_t size, ...);
```
### Description
Init **array** with custom **size** and values. If **size** is equal to 0, **array** is empty with a size of 1.

### Returns
Return 1 if **array** have been initialised properly. Else 0.