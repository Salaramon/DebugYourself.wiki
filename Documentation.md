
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
> Optional names of 
<span style="color:blue">some *blue* text</span>.
<p style="background-color:Tomato;">Lorem ipsum...</p>

## ObjectVariableRegister
## GlobalFunctionRegister
## FundamentalVariableRegister
# Binders
# Messaging