Saving imp notes to remember in C++ interview prep......



### 2.2 Function Return Value....
- Mostly just basic stuff that the return value of a function is declared like : 
	  return funcName(parameter1, parameter2, ...)
- The function returns a value to the caller back which is copied by the caller and the controll is returned back to the caller.


** C++ standard does not allow other functions to call main() but C does so some C++ compiler can support this...
** global  variables are initialised before the main function is called thus if there is any function calls during global variables initialisation it would be called before main..

** Return value of main implies status code : 0 -> Good Job everything worked...
other status codes EXIT_SUCCESS and EXIT_FAILURE
main function implicitly returns 0;

## 2.3 Void functions
Basic stuff...

## 2.4 Function Paramters and arguments
Unnamed params, In C++ you can omit the name of parameters which are not used in the function  (also called as unrefrenced params) the function defintion in that case would look like below.
void functionName(int  /* count*/ ) {}. Unnamed params are used in ++ and -- operators to determine postfix or prefix....


## 2.5 Local scope...
Variables defined  inside braces dies inside braces.
- Lifetime is runtime property and scope is compile time property. A variable defined in a function dies when the function call completes. Local variables got local scope, Global ones got global... 
- Local variables are defined just before it's first use.
- Temporary object -> output of functions that are not stored in a variable is stored in temporary object. It does not have a name or scope.


## 2.7 Forward Declerations and Definition
Some complier complies the code line by line in which case If function definition comes after the function call, The compiler will throw error . 2 ways to fix here define the function before the function call and the other way is:
Forward decleration: In forward decleration you provide the method signature to the compiler beforehand and later provide the definition. The method signature look like below
returnType functionName(int param1, int param2); here paramName is optional but suggested.

Forgetting to provide body for a declared function will call linking issue..


## 2.8 Multiple Code files....
When working with multiple files you need forward declaration for the function defined in different file. Complier complies each file individually, thus the need for forward declaration. and Linker linkes the definition for the declaration.

## 2.9 Naming collision and introduction to namespaces
