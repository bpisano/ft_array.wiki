# Declaration
`t_array` is a typedef of `void **`. Declare a `t_array` as the following : 

`t_array my_array;`

# Initialisation
To work properly, a `t_array` must be initialised after its declaration. You can initialise a `t_array` with the size you want. To initialise an empty array, use `ar_init(t_array *array, size_t *size)` as the following : 

```c
t_array my_array;

ar_init(&my_array, 0);
```

# Managing data
`t_array` are designed to manage data easily. Here is a few example of what you can do with it : 
```c
t_array my_array;

ar_init(&my_array, 0);

// Appending data
ar_append(&my_array, "Hello"); // ["Hello"]
ar_append(&my_array, "World"); // ["Hello", "World"]
ar_append(&my_array, "!");     // ["Hello", "World", "!"]

// Getting infos
ar_count(my_array);            // 3

// Removing data
ar_remove_at(&my_array, 1);    // ["Hello", "!"]
ar_remove_first(&my_array);    // ["!"]
ar_remove_last(&my_array);     // []
```

# Fetching data
Because `t_array` is a typedef of `void **`, you have to cast the data you want to fetch. To get data, do as the following : 
```c
t_array my_array;

ar_init(&my_array, 0);
ar_append(&my_array, "Hello");

printf("%s\n", (char *)my_array[0]); // "Hello"
```