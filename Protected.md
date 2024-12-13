## Definition
#### The protected access modifier in C++ allows class members (variables or methods) to be accessible; within the class itself, by derived classes (inheritance), and it is not accessible to objects of the class (from outside the class hierarchy).

- It can also be accessed by "friends"

## Examples
```
#include <iostream>
using namespace std;

class Base {
protected:
    int protectedValue; // Protected member

public:
    void setProtectedValue(int value) {
        protectedValue = value;
    }
};

class Derived : public Base {
public:
    void showProtectedValue() {
        cout << "Protected Value: " << protectedValue << endl; // Accessed in derived class
    }
};

int main() {
    Derived obj;

    obj.setProtectedValue(42); // Accessible through Base's public method
    obj.showProtectedValue();  // Accessing protected member from derived class

    // obj.protectedValue = 10; // Error: Cannot access protected member directly

    return 0;
}


```