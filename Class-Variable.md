## Definition
#### class variable in C++ is an attribute that belongs to an instance of the class. Each object of the class has its own separate copy of non-static variables, and modifying one object's variable does not affect others.

## Examples
```
#include <iostream>
using namespace std;

class Person {
private:
    string name;  
    int age;      

public:
    
    Person(string initName, int initAge) : name(initName), age(initAge) {}

    
    void display() const {
        cout << "Name: " << name << ", Age: " << age << endl;
    }

  
    void setName(const string& newName) {
        name = newName;
    }

    void setAge(int newAge) {
        age = newAge;
    }
};

int main() {
    // Creating two separate instances of Person
    Person person1("Alice", 25);
    Person person2("Bob", 30);

    // Displaying initial values
    cout << "Before modification:" << endl;
    person1.display(); // Outputs: Name: Alice, Age: 25
    person2.display(); // Outputs: Name: Bob, Age: 30

 
    person1.setName("Eve");
    person1.setAge(35);

    // Displaying updated values
    cout << "\nAfter modification of person1:" << endl;
    person1.display(); // Outputs: Name: Eve, Age: 35
    person2.display(); // Outputs: Name: Bob, Age: 30

    return 0;
}

```