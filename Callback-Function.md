Function's name can be paramter of other function2, at this time, this function is callback function.

### 1. USAGE

a. Issue notifications at an appropriate moment.

b. Make the code more flexible.

c. Enhance efficiency.

` typedef int (*fp) (int,int); ` is a function pointer for callback. We can regard a function name as defined in pointer form.

```c
#include <stdio.h>

//Define a operation function
int add(int a, int b) { return a + b}

//Define a function pointer type
typedef int (*fp) (int,int);

//Accept and invoke a callback function
int calc (fp callback, int x, int y){
    return callback(x, y);
}

int main{
    fp pfunc = add;  //the address of dunction add is assigned to pfunc
    printf("%d\n",pfunc(2,2));

    int a = 1, b = 2;
    printf("add(%d, %d) = %d\n", a, b, calc(add, a, b);
    //`add`' address is passed to `calc` as a callback function.

    retrun 0;
}
```



