
# Token types: <br>
1. Operator: Every operator that can be applied in an expression. This includes evaluators, prefix and postfix operators, assignment operators, and logical operators.
2. Punctuator: Everything that indicates to the complier the specifics of what a statement means. Includes end of line semicolons, commas, etc
3. Modifier: Everything that can be applied to a variable or data structure to hint at how it should be accessed or operated on.
4. Type: Anything that can be used to indicate variable type. Note, modifiers such as pointer and array are applied to the variables, not the type despite the prefix syntax.
5. Constructs: A set of keywords used to navigate data constructs like structs, types, switch statements, if statements and loops.

# Syntax: <br>
Most of the syntax is identical to C as of now, so that is usually a good place to start. There are, however some differences. <br>
# Typedefs: 
In C, typedefs are written with the type you're setting it to first and the identifier second. In Cim, the order is switched, so instead of 
<code>typedef int uint32</code> its <code>typedef uint32 int</code> <br>
I thought this order made more sense because it reminds me of an evaluation of <code>uint32 = int</code> <br>

## Definitions: 
During the parsing process, the language sets up the maps associating identifiers to types and functions, etc, so there is no need to declare functions and classes/structs anymore. I have updated potential syntax conflicts. You may wonder how the language is going to handle external dependencies. To handle that, at this point, I am planning on implementing an import system where each import is resolved at compile time to make sure return types and input arguments are correct. We will see how that goes.<br>

## Semicolons on classes and structs:
I am removing the needs to include semicolons at the end of class and struct definitions. I am having a difficult time understanding why C++ made this decision in the first place.

## Struct and class pointer access:
The dot operator will work for both pointer types and value types. There isn't a good reason to use '->' when its a pointer. Yes, it makes the code more explicit, but I think the readability tradeoff is preferred.

## Doing away with the standard preprocessor. I will replace this with a more secure macro system that I'll think of later.

## More will be updated in time
