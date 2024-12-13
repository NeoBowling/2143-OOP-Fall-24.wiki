## Definition
#### Method overloading allows multiple functions in the same scope to share the same name but differ in:

- Number of parameters.
- Type of parameters.
- Order of parameters.
- This is a feature of polymorphism, where a function's behavior changes based on its signature.

#### Rules for Method Overloading
- Same function name with different parameter lists.
- Return type does not differentiate methods; the compiler resolves overloading based only on the parameter list.
## Examples
```
#include <iostream>
using namespace std;

class Calculator {
public:
    // Overloaded method: add(int, int)
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded method: add(double, double)
    double add(double a, double b) {
        return a + b;
    }

    // Overloaded method: add(int, int, int)
    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator calc;

    // Call different versions of the add() method
    cout << "Sum (int): " << calc.add(3, 4) << endl;          // Calls add(int, int)
    cout << "Sum (double): " << calc.add(3.5, 2.5) << endl;  // Calls add(double, double)
    cout << "Sum (int, 3 args): " << calc.add(1, 2, 3) << endl; // Calls add(int, int, int)

    return 0;
}


```