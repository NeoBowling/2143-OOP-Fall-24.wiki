## Definition
#### a destructor is a special member function that is automatically called when an object goes out of scope or is explicitly deleted. Its primary purpose is to release resources allocated to the object, such as memory, file handles, or network connections.

### Characteristics of Destructors
#### Same Name as the Class:

* A destructor has the same name as the class, preceded by a tilde ~.
#### No Parameters:

* Destructors cannot take arguments or have return types.
#### Automatic Invocation:

#### Called automatically when:
* The object goes out of scope.
* The delete operator is used on a dynamically allocated object.
#### One Per Class:

* A class can have only one destructor.
#### Cannot Be Overloaded:

* Destructors cannot be overloaded.
#### Virtual Destructors:

* Useful in base classes to ensure derived class destructors are called when deleting objects through a base class pointer.
## Examples
```
#include <iostream>
using namespace std;

class Demo {
public:
    // Constructor
    Demo() {
        cout << "Constructor called!" << endl;
    }

    // Destructor
    ~Demo() {
        cout << "Destructor called!" << endl;
    }
};

int main() {
    cout << "Creating object..." << endl;
    Demo obj; // Constructor is called here

    cout << "Exiting main..." << endl;
    // Destructor is called automatically when obj goes out of scope

    return 0;
}

```