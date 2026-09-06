The data pointed to by the pointer is actually an address.

```c
int i = 1;    //假设i的addr是0x1000，那么在0x1000写入的data是1
int *p = i;   //p 实际存储的是0x1000， *p的data才是1
```

### 1. Why use pointer

a. When a function need return multiple data, use pointer can modify data directly.

b. By returning data via a pointer, the function can indicate its state by returning specific values such as 0, -1, true, or false.

c. If we want to pass a structure into a function, passing the structure itself directly incurs relatively high overhead. Therefore, passing a pointer is more lightweight.

### 2. ATTENTION

a. The pointer should not be used if it has not been initialized. At this time, this pointer's data is a random data. If give a value directly to it, it's mean change the address's data to this value. If the content of this address cannot be modified, a serious error will occur.

b. When a array as a parameter of function, it will become a pointer. In reality, the parameter passed here is actually the address of the first element of this array. But it can still use `[]` to calculate.

` void function(int array[])`, then `sizeof(array) == sizeof(int *)`

As a function prototype, the following expression is equivalent.

```c
int sum(int *ar, int n);
int sum(int *, int);
int sum(int ar[], int n);
int sum(int [], int);
```
An array variable itself represents an address; therefore, an array variable is a special type of pointer.
`int a[10]; int *p = a`At this time we don't need `&` to get address. But the element of array is variable, so we need use `&` : `a == &a[0]`

`[]` can be used by both of array and pointer: `*p <==> p[0] <==> a[0] <==> *a`. *p, p[0], a[0], and *a all represent the value of the first element of the array; whereas the standalone variable a refers to a pointer (address) pointing to the first element.

```c
int a[10] = {0};
int *p = a;     // is equivalent to：p = a;
```

`a` is cast to an address of type `int*` (i.e., `&a[0]`), and this address is stored in the pointer variable `p`; however, `*p` is not at all involved in the assignment.

`*` can be used by both of array and pointer: `*a = 1; <==> a[0] = 1;`

`*p = a; *(p + n) == a[n];`

Arrary is a `const pointer` so it can not be assigned.

### 3. const
If a pointer is const, it's mean when this pointer get the address of a variable, it casn not point others.

If a pointer point a const, we can not change the varilablle by this pointer(it dosen't make this varilable become a const).
```c
int * const p = &i;
*p = 26; //OK
p++;    //ERROR

const int * p = &i;
*p = 1;  //ERROR *p is const
i = 1;   //OK
p = &j;  //OK
```

The array variable is already a const pointer; the `const` keyword here indicates that each element of the array is of type `const int`. Therefore, the value must be assigned through initialization.

#### TIPS · How to determine who is `const`:

Check whether the `const` keyword appears before or after the `*`.

const int * p1 = &i;  *p1 can not be changed.

int const * p2 = &i;  *p2 can not be changed.

int * const p3 = &i;  p3 can not be changed.

### 4. arithmetic

These arithmetic operations can be applied to pointers: 

a. Adding or subtracting an integer from a pointer (+, +=, -, -=) 

b. Incrementing or decrementing a pointer (++/--) 

c. Subtracting two pointers: `p1 - p2 = (address1 - address2)/sizeof(tpye)`. It means how many elements between these two pointers. Take care:  the C allows you to obtain the address of the element immediately following the last element of an array, provided that you do not dereference it.

`*p++` is commonly used for continuous space in array-based data structures. The priority of * is not higher than ++. So the mean of *p++ is that retrieve the data referenced by p; after completing this, move p to the next position.

