## Definition
#### Exception handling in C++ is a mechanism that allows developers to handle runtime errors or exceptions gracefully, ensuring the program continues to run or terminates cleanly without crashing unexpectedly.

### Key Concepts in Exception Handling
#### Exception:

An exception is an error or unexpected event that disrupts the normal flow of a program.
#### C++ Keywords for Exception Handling:

- try: Block that contains code that might throw an exception.
- throw: Used to signal that an exception has occurred.
- catch: Block that handles the exception thrown by throw.

#### Syntax:

```
try {
    // Code that might throw an exception
    throw exception; // Exception is thrown here
} catch (type exception) {
    // Code to handle the exception
}
```
#### Catch-All Handler:

- Use catch(...) to catch any type of exception.
#### Custom Exception Classes:

- You can create your own exception classes to handle specific error types.
## Examples
```
#include <iostream>
using namespace std;

int divide(int numerator, int denominator) {
    if (denominator == 0) {
        throw "Division by zero error!"; // Throwing a string exception
    }
    return numerator / denominator;
}

int main() {
    try {
        int num = 10, denom = 0;
        cout << "Result: " << divide(num, denom) << endl; // This will throw an exception
    } catch (const char* e) { // Catching a string exception
        cout << "Exception caught: " << e << endl;
    }

    return 0;
}


```