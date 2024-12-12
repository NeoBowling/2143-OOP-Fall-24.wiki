## Definition
#### A constructor is a special member function that is automatically called when an object of a class is created. Its primary purpose is to initialize the attributes (data members) of the class

####  Same Name as the Class:
A constructor has the same name as the class.

#### No Return Type:
Constructors do not have a return type, not even void.

#### Automatic Invocation:
Constructors are called automatically when an object is instantiated.

#### Overloading:
Multiple constructors can be defined in a class with different parameter lists (constructor overloading).

#### Default Constructor:

If no constructor is explicitly defined, the compiler provides a default constructor

## Examples
```
#include <iostream>
using namespace std;

class Person {
private:
    string name;
    int age;

public:
    // Default constructor
    Person() {
        name = "Unknown";
        age = 0;
    }

    // Parameterized constructor
    Person(string initName, int initAge) {
        name = initName;
        age = initAge;
    }

    // Copy constructor
    Person(const Person& other) {
        name = other.name;
        age = other.age;
    }

    // Method to display details
    void display() const {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

int main() {
    // Using default constructor
    Person p1;
    p1.display();  // Outputs: Name: Unknown, Age: 0

    // Using parameterized constructor
    Person p2("Alice", 25);
    p2.display();  // Outputs: Name: Alice, Age: 25

    // Using copy constructor
    Person p3 = p2;
    p3.display();  // Outputs: Name: Alice, Age: 25

    return 0;
}

```