## Definition
### Declaration:

#### Attributes are declared as variables inside a class. Access modifiers determine whether attributes are public, private, or protected.

### Encapsulation:

#### Attributes are often made private or protected to prevent direct access. public methods (getters and setters) are used to access and modify them.

### Initialization:

#### Attributes can be initialized using: Constructors. Member initialization lists. Default values (in C++11 and later).

## Examples
```
#include <iostream>
#include <string>
using namespace std;

class Person {
private:
    // Attributes (properties)
    string name;    // Encapsulated property
    int age;        // Encapsulated property

public:
    // Constructor to initialize properties
    Person(string initName, int initAge) : name(initName), age(initAge) {}

    // Getter for `name`
    string getName() const {
        return name;
    }

    // Setter for `name`
    void setName(const string& newName) {
        name = newName;
    }

    // Getter for `age`
    int getAge() const {
        return age;
    }

    // Setter for `age`
    void setAge(int newAge) {
        if (newAge >= 0) { // Validation
            age = newAge;
        } else {
            cout << "Age cannot be negative!" << endl;
        }
    }

    // Method to display the attributes
    void display() const {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

int main() {
    // Creating an object of the Person class
    Person person("John", 25);

    // Accessing attributes using getters
    cout << "Initial Name: " << person.getName() << endl;
    cout << "Initial Age: " << person.getAge() << endl;

    // Modifying attributes using setters
    person.setName("Jane");
    person.setAge(30);

    // Displaying updated attributes
    person.display();

    // Attempting to set an invalid age
    person.setAge(-5);

    return 0;
}

```
### Private Attributes (name, age):

#### These are encapsulated within the Person class.
#### They cannot be directly accessed or modified outside the class.

### Getters and Setters:

#### getName() and getAge() provide read access to private attributes.
#### setName() and setAge() allow controlled modification of private attributes.
#### setAge() includes a validation check to prevent invalid data.