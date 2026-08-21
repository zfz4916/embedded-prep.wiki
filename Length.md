We all know different characters have different length. Sometimes, we shuould use the length to compute an array, the string pointed to by a pointer, a linked list ang so on.

But different algorithms are required depending on the specific scenario. So this message is used to summarise these usage instructions.
### 1. sizeof
Returns the number of bytes occupied by a type or variable. The return type is `size_t`; when printing the result, use `%zu`.

When using `sizeof` on a string array, the returned value should -1, because `sizeof` includes the '\0' character in its calculation.

