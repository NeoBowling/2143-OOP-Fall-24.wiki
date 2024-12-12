## Definition
#### Abstraction is a programming concept where you focus on the essential features of a system or object, ignoring the irrelevant details. It helps in reducing complexity by exposing only the necessary functionality while hiding the underlying implementation.

## Examples
```
#include <iostream>
using namespace std;

// Abstract Base Class
class Animal {
public:
    virtual void makeSound() = 0; // Pure virtual function
    virtual ~Animal() {}
};

// Concrete Class 1
class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Woof!" << endl;
    }
};


int main() {
    Animal* animal1 = new Dog();
    animal1->makeSound();
    delete animal1;
    

    return 0;
}
```
