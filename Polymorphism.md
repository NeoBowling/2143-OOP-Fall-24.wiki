## Definition
#### Polymorphism is a core concept of object-oriented programming (OOP) that allows objects to take on multiple forms. In C++, polymorphism enables the same interface to behave differently depending on the object that implements it.

#### Polymorphism is categorized into two types:

**Compile-Time Polymorphism** (Static Binding)
- Achieved through function overloading and operator overloading.
- Compile-time polymorphism occurs when the method to call is determined during compilation.

**Runtime Polymorphism** (Dynamic Binding)
- Achieved through method overriding using virtual functions.
- Runtime polymorphism allows method calls to be determined dynamically based on the object type.

## Examples
Compile-time polymorphism
```
#include <iostream>
using namespace std;

class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }
    double add(double a, double b) {
        return a + b;
    }
};

int main() {
    Calculator calc;
    cout << "Sum (int): " << calc.add(3, 4) << endl;
    cout << "Sum (double): " << calc.add(3.5, 2.5) << endl;
    return 0;
}


```
Run-time Polymorphism:
```
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() {  // Virtual function
        cout << "Drawing a generic shape" << endl;
    }
};

class Circle : public Shape {
public:
    void draw() override {  // Overriding base class method
        cout << "Drawing a circle" << endl;
    }
};

class Square : public Shape {
public:
    void draw() override {
        cout << "Drawing a square" << endl;
    }
};

int main() {
    Shape* shapePtr;
    Circle circle;
    Square square;

    shapePtr = &circle;
    shapePtr->draw(); // Output: Drawing a circle

    shapePtr = &square;
    shapePtr->draw(); // Output: Drawing a square

    return 0;
}
```