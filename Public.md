## Definition
#### The public access modifier allows class members (variables or methods) to be accessible from anywhere in the program, as long as the object of the class or a derived class instance exists.

## Examples
```
#include <iostream>
using namespace std;

class Person {
public:
    string name;  // Public member
    int age;      // Public member

    void introduce() {  // Public method
        cout << "Hi, I am " << name << " and I am " << age << " years old." << endl;
    }
};

int main() {
    Person person;
    person.name = "Alice";  // Directly accessing public members
    person.age = 25;

    person.introduce();     // Calling a public method

    return 0;
}

```