## Definition
#### the private access modifier restricts access to class members (variables and methods) to within the class itself. Members declared as private cannot be accessed directly from outside the class or by derived classes
#### This promotes data hiding, security, and modular design

**Except:** It can be accessed by "friends"
## Examples
```
#include <iostream>
using namespace std;

class Person {
private:
    string name;   // Private member
    int age;       // Private member

public:
    // Setter methods
    void setName(string personName) {
        name = personName;
    }

    void setAge(int personAge) {
        if (personAge >= 0) {
            age = personAge;
        } else {
            cout << "Age cannot be negative!" << endl;
        }
    }

    // Getter methods
    string getName() {
        return name;
    }

    int getAge() {
        return age;
    }
};

int main() {
    Person person;

    // Access private members via public methods
    person.setName("Alice");
    person.setAge(25);

    cout << "Name: " << person.getName() << endl; // Output: Name: Alice
    cout << "Age: " << person.getAge() << endl;   // Output: Age: 25

    // person.name = "Bob"; // Error: 'name' is private
    // person.age = 30;     // Error: 'age' is private

    return 0;
}


```