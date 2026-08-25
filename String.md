String is ended by `0` or `'\0'`.

\#include <string.h>

### 1. putchar

 `int putchar(int c)` return the number of string had input, EOF(-1) means output fault.

### 2. getchar

`int getchar(void)` read a character from the standard input. Windoes use `ctrl + Z` (Unix use `ctrl +D`)to finish input, at this time, getchar will return EOF.

The input data is first transmitted to the shell; after being processed by the shell, it is then sent to the computer. Similarly, the computer's output is first sent to the shell; after being processed by the shell, it is then sent to the output device.

### 3. strlen



`size_t strlen(const char *s)` return the number of string (don't include '\0'). By contraries, `sizeof` return the number of string including '\0'.

### 4. strcmp

`int strcmp(const char *s1, const char *s2);` compare two strings. If s1 == s2, return 0; else if s1 > s2, rerturn 1; else if s1 < s2, return -1. To determine which string is longer, simply check their positions in the ASCII table.

The comparison between two strings is always false, because the two strings do not occupy the same memory address. When using the '==' operator for comparison, the comparison is based on the memory addresses of the strings.So we need strcmp.

#### 4.1 strncmp

`int strncmp(const char * s1, const char *s2, size_t n);` 

'n' means just compare the first n.

### 5. strcpy (unsafe)

`char * strcpy(char * restrict dst, const char * restrict src);` copy src to dst. Resreict means src and dst do not overlap(their addresses do not share any common parts). Finally it return dst.

```c
char * dst = (char *)malloc(strlen(src)+1);
dst = strcpy(dst, src);
```
#### 5.1 strncpy (safe)

`char * strncpy(char * restrict dst, const char *restrict src, size_t n);1`
'n' means the number to be computed.

### 6. strcat (unsafe)

` char * strcat(char * restrict s1, const char * restrict s2);` append s2 to the end of s1, forming a longer string. It finally return s1. Attention: s1 must have enough space.

#### 6.1 strncat(safe)

`char * strncat(char * restrict s1, const char * restrict s2, size_t n);`
'n' means the number to be computed.

### 7. strchr strrchr

`char * strchr(const char * s, int c);`

The position of the first occurrence of c from the left

`char * strrchr(const char * s, int c);`

The position of the first occurrence of c from the right.

### 8. strstr strcasestr

`char * strstr(const char *s1, const char *s2);`

The position of the first occurrence of string s2 from the left.

`char * strcasestr(const char *s1, const char *s2);`

The position of the first occurrence of string s2 from the left. At teh same time, it 
ignore case.