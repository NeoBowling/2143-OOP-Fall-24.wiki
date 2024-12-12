## Definition
#### the friend keyword allows a function or class to access the private and protected members of another class. It is often used to provide controlled access to the inner workings of a class, while still maintaining encapsulation.

### Scope of Friendship:

#### Friendship is not transitive, inherited, or reciprocal:
- Transitive: If A is a friend of B, and B is a friend of C, A is NOT automatically a friend of C.
- Inherited: A derived class does NOT inherit friendship from its base class.
- Reciprocal: If A is a friend of B, B is NOT automatically a friend of A.
## Examples
```
#include <iostream>
using namespace std;

class Box {
private:
    double width;

public:
    // Constructor
    Box(double w) : width(w) {}

    // Declare friend function
    friend double getWidth(Box b);
};

// Friend function definition
double getWidth(Box b) {
    return b.width; // Can access private member 'width'
}

int main() {
    Box b(10.5);
    cout << "Width of the box: " << getWidth(b) << endl;
    return 0;
}


```