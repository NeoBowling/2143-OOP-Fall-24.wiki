## Definition
#### Method overriding occurs when a derived class provides its own implementation of a method that is already defined in its base class. This allows a derived class to modify or extend the behavior of a base class method while keeping the same method signature.

### Key Characteristics of Method Overriding
#### Inheritance:

- Overriding requires a base class and a derived class.
#### Same Signature:

- The overridden method in the derived class must have the same name, parameters, and return type as the method in the base class.
#### Virtual Functions:

- The base class method must be declared with the virtual keyword to allow overriding.
#### Polymorphism:

- Overriding enables runtime polymorphism, where the method to execute is determined by the type of the object at runtime.
## Examples
```
#include <iostream>
using namespace std;

class Base {
public:
    virtual void display() {  // Virtual function
        cout << "Base class display()" << endl;
    }
};

class Derived : public Base {
public:
    void display() override {  // Override base class method
        cout << "Derived class display()" << endl;
    }
};

int main() {
    Base* basePtr;            // Pointer to base class
    Derived derivedObj;

    basePtr = &derivedObj;    // Base class pointer points to derived class object

    basePtr->display();       // Calls Derived's display() due to runtime polymorphism

    return 0;
}


```