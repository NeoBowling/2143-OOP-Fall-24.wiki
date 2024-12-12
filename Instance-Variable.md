## Definition
#### An instance variable in object-oriented programming is a variable that is associated with a specific instance of a class. Each object (instance of a class) has its own copy of instance variables, meaning their values can differ from one object to another.

## Examples
```
#include <iostream>
using namespace std;

class Person {
private:
    string name;  // Instance variable
    int age;      // Instance variable

public:
    // Constructor
    Person(string n, int a) : name(n), age(a) {}

    // Member function to display details
    void display() {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

int main() {
    Person person1("Alice", 25);  // First instance
    Person person2("Bob", 30);    // Second instance

    person1.display();  // Output: Name: Alice, Age: 25
    person2.display();  // Output: Name: Bob, Age: 30

    return 0;
}

```