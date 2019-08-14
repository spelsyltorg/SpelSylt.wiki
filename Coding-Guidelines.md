## Naming
Names are expected to state what they are representing. Do not name your variable _x_ unless it is the literal x-value of either a vector or a coordinate axis.

### Variables
We use CamelCase for var names. Every new word should have a capitalised letter starting it. I.e _VariableNameInCamelCase_ 

### Classes, structs and enums
* We prefix classes with a capital C. 
* We prefix structs with a capital S.
* We prefix enums with a capital E.

## Prefix guidelines
We do not prefix or suffix based on data type. I.e Some coding policies determines that pointers should be either suffixed or prefixed with _ptr_, we do not do this.

## Arguments
Arguments are prefixed with _In_ if they are not changing on the callers side when passed through to the function. They are prefixed with _Out_ if they do.