## Reading

The command **# variable** is used to read from stdin into the variable. 

The **#** behaves differently depending on the **type** of variable.

### Note
Headache is only able to read 8 bit numbers.

Reading an input number of more than 8 bits is **undefined behavior**.

### Example

    void main(){
        byte a;
        @"Please enter a 8 bit number:"
        #a;
        @"Variable a receives ";@a;@" from input.\n";
    }

### Alternative

The **#** can be swapped for **read**

In fact:
    
    #x;
    read x;

are both valid and are the **same command** in Headache.










