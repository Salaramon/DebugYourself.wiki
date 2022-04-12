
# Registers
## ClassFunctionRegister
ClassFunctionRegisterCreate - Data relation lookup between class type and belonging functions.
### Specification
```c++
template<auto... functionPointers>
class ClassFunctionRegister{
template<class... Parameters>
ClassFunctionRegister(Parameters... names);
};
```
### Parameters
**functionPointers...**
> List of all function addresses to keep track of in one class.
_names..._
> Optional names of **functionPointers...** in same order.
> These names will be displayed with the database entry.

## ObjectVariableRegister
## GlobalFunctionRegister
## FundamentalVariableRegister
# Binders
# Messaging