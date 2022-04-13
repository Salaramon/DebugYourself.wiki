
# Registers
## ClassFunctionRegister
ClassFunctionRegisterCreate - Data relation lookup between class type and belonging functions.
> **Specification**
```c++
template<auto... functionPointers>
class ClassFunctionRegister{
    template<class... Parameters>
    ClassFunctionRegister(Parameters... names);
};
```
> **Parameters**

`functionPointers...` _List of all function addresses to keep track of in one class._

`names...` _Names of **functionPointers...** in same order. These names will be displayed with the database entry._ If left blank or set to nullptr it will be tagged as #UNNAMED in the entry.

### Description
Used to get name

### Errors



## ObjectVariableRegister
## GlobalFunctionRegister
## FundamentalVariableRegister
# Binders
# Messaging