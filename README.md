# c-lang-basics
All related to c

### varibale and constant 
- variable is like a container which can hold a particular type of value, which type is defined by the datatype
- holds a single value at a time
- eg: ```int x;``` this is initialised by garbage values
- x is variable , int is datatype
- when variable is defined memory is allocated for it(2 bytes or 4 bytes for integer which varries compiler to compiler)
- value that was present in those 2 byte is known as garbage value.
- eg: ```x = 5;```
- the value which is assigned to the variable for the 1st time is called initialization
- declaration is variable introduces a variables name and type to the compiler without allocating the memory .
- definition actually creates the variable and reserves memory space for it 

### datatype 
- types of data which user wants to store in memory 

- _______________________________
            datatype
                |
                |-predefined/primitive/builtin
                |               |
                |               |-int
                |               |-float
                |               |-double
                |               |-char
                |               |-void
                |
                |-user defined
                       |-structure
                       |-union
                       |-enum

- int: it is used to define variables which can store integer values
    ex: ```int x; x = 7```                
- float: used to define variables which can store decimal value
    ex: ```float y : y = 5.0```

### first programming

- 
```
#include <stdio.h> --------> standard I/O header file
   |-------->file inclusion --|--> pre processor directive
                              |--> 
    void main(){
    int x,y,z;
    printf("Enter 1st number:\n");
    scanf("%d",&x);
    printf("Enter 2nd number:\n");
    scanf("%d",&y);
    z=x+y;
    printf("%d",z);
}
```