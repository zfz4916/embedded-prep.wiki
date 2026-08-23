We all know different characters have different length. Sometimes, we shuould use the length to compute an array, the string pointed to by a pointer, a linked list ang so on.

But different algorithms are required depending on the specific scenario. So this message is used to summarise these usage instructions.
### 1. sizeof
Returns the number of bytes occupied by a type or variable. The return type is `size_t`; when printing the result, use `%zu`.

When using `sizeof` on a string array, the returned value should -1, because 'sizeof' includes the `'\0'` character in its calculation.

When using 'sizeof' on a pointer, the result actually rapresents the size of the pointer itself, not the size of the data that the pointer points to. If we use 'sizeof' with a '*point' we will only get the size of the first data element.

When an array is used as a parameter, it is treated as a pointor; therefore, 'sizeof' returns the size of the pointor, not the size of the array.

When used with a structure, the complier should padding the size of it. This involves memory alignment, as the size of a structure id not simply equal to the sum of the sizes of all its members.

'sizeof' returns the memory  of variable  or types instead of the numbers of these. If the parameters is array, returns the whole size (numbe * type). If it's a pointer, returns the size of the pointer's addreas. The character's size always 1.

So, how do you get the size of an array? Use this: `sizeof(array)/sizeof(array[0])`, Becaue of all the elements of an array are only have a same type, so divided by the any emelemt, we call aquire the number of elements in the array.