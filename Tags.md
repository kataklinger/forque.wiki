### Type of Tags

Library offers following choice of that of tag type:
1) Static tag - ` frq::stag` class template, taking number of elements the tag has, its size, and their types
2) Dynamic tag - ` frq::dtag` class template, taking only allocator type

### Static Tags

Static tags have structure, size and type of values at each level, defined at the compile time. Static tags own values stored in them. Copying/destroying tags will copy/destroy stored values.

`frq::stag` class template takes size which defines number of elements that tag contains, which in turn defines tag’s level. List of types have to be the same for all tag levels used by the same queue:

| Level: | 0 | 1 | 2 |
| --- | --- | --- | --- |
| `stag<3, int, string, float>` | `77` | `"x"` | `12.3` |
| `stag<2, int, string, float>` | `8` | `"y"` |  |
| `stag<1, int, string, float>` | `10` |  |  |

`frq::stag` can be constructed from tuple of fitting size containing defined types or providing the list of arguments to the constructor which will be used to initialize corresponding values in tag.

The type can return tag’s size:`size()`; tuple containing values in the tag: `values()`; and value at the highest available level: `key()`.

`frq::stag_t` type alias provides way to defined `stag` type at the highest level for specified list of type.

### Dynamic Tags

Dynamic tags have no restriction on size or type of values at each level. Tag size can increase during the execution and types of values can differ for each level and even for the children of the same parent.

| Level: | 0 | 1 | 1 |
| --- | --- | --- | --- |
| Dynamic Tag #1 | `8` | `"x"` | `12.3` |
| Dynamic Tag #2 | `8` | `7.9` |  |
| Dynamic Tag #3 | `"y"` | `8` |  |

This is achieved through type erasure. Contained type type have to support hashing and equality comparison in order to be used with dynamic tags. Values referenced by dynamic tags are shared, not owned as it is case for static tags.

`frq::dtag` class template is only parameterized by allocator used foo type erasure purposes. Values stored in dynamic tags are wrapped by `frq::dtag_node` type that does type erasure and user can interact with values through `frq::dtag_value` type. `frq::dtag_node` provides interface for hashing, equality comparison and string formatting of stored values. `frq::dtag_value` type is regular type providing access to underlying node storing actual value.

`frq::dtag` can be constructed from sequence of `dtag_value`s or by providing list of arguments to the constructor which will initialize corresponding values in the tag. Hashing operation and equality comparison can be provided which is going to be used by constructed `dtag_node`.

Dynamic tags offer the similar interface as static tags. They can provide: `size()`; vector of `tag_value`s containing references to values in the tag: `values()`; and `tag_value` at the highest available level: `key()`. Additional accessor is provided that allows user to get tuple of values stored in tag: `pack()`. Number and types of template arguments provided to `pack` function template must match number and types of values stored in the tag, otherwise behavior is undefined.

`frq::default_hash_compare` type, that is used in case user type is not provided during tag construction, forwards hash computation to `std::hash<T>` and equality comparison to `std::equal_to<T>`.